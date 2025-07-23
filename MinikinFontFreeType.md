```cpp
#include <jni.h>
#include "minikin/Typeface.h"
#include "SkTypeface.h"
#include "MinikinFontSkia.h"

sk_sp<SkTypeface> GetSkTypefaceFromJava(JNIEnv* env, jobject jtypeface) {
    jclass typefaceClass = env->FindClass("android/graphics/Typeface");
    jfieldID nativeInstanceField = env->GetFieldID(typefaceClass, "native_instance", "J");
    jlong nativePtr = env->GetLongField(jtypeface, nativeInstanceField);

    // Cast to minikin::Typeface
    std::shared_ptr<minikin::Typeface> minikinTf =
        reinterpret_cast<minikin::Typeface*>(nativePtr);
    if (!minikinTf) return nullptr;

    // Downcast to TypefaceImpl (defined in AOSP)
    const auto* impl = static_cast<const minikin::TypefaceImpl*>(minikinTf->getImpl());
    if (!impl) return nullptr;

    // Lấy MinikinFontSkia*
    const minikin::MinikinFont* minikinFont = impl->getFont(0).font.get();
    const minikin::MinikinFontSkia* skiaFont =
        static_cast<const minikin::MinikinFontSkia*>(minikinFont);

    return skiaFont->GetSkTypeface(); // trả về sk_sp<SkTypeface>
}
```

```cpp
#include "MinikinFontFreeType.h"
#include <cstring>
#include <stdexcept>

MinikinFontFreeType::MinikinFontFreeType(const std::shared_ptr<std::vector<uint8_t>>& fontData, float size)
    : mFontData(fontData), mSize(size) {
    if (FT_Init_FreeType(&mLibrary) != 0) {
        throw std::runtime_error("Failed to init FreeType");
    }

    if (FT_New_Memory_Face(mLibrary, mFontData->data(), mFontData->size(), 0, &mFace) != 0) {
        throw std::runtime_error("Failed to create FreeType face");
    }

    FT_Set_Char_Size(mFace, 0, static_cast<FT_F26Dot6>(size * 64), 0, 0);
}

MinikinFontFreeType::~MinikinFontFreeType() {
    if (mFace) {
        FT_Done_Face(mFace);
    }
    if (mLibrary) {
        FT_Done_FreeType(mLibrary);
    }
}

float MinikinFontFreeType::GetHorizontalAdvance(uint32_t glyph_id, const minikin::MinikinPaint& paint,
                                                minikin::FontFakery fakery, bool isRtl) {
    if (FT_Load_Glyph(mFace, glyph_id, FT_LOAD_DEFAULT) != 0) return 0;
    return mFace->glyph->advance.x / 64.0f;
}

void MinikinFontFreeType::GetBounds(minikin::MinikinRect* bounds, uint32_t glyph_id,
                                    const minikin::MinikinPaint& paint, minikin::FontFakery fakery,
                                    bool isRtl) {
    if (FT_Load_Glyph(mFace, glyph_id, FT_LOAD_DEFAULT) != 0) return;
    FT_GlyphSlot slot = mFace->glyph;
    bounds->set(slot->metrics.horiBearingX / 64.0f,
                -(slot->metrics.horiBearingY - slot->metrics.height) / 64.0f,
                (slot->metrics.horiBearingX + slot->metrics.width) / 64.0f,
                slot->metrics.horiBearingY / 64.0f);
}
```

```cpp
#pragma once

#include <minikin/MinikinFont.h>
#include <ft2build.h>
#include FT_FREETYPE_H

class MinikinFontFreeType : public minikin::MinikinFont {
public:
    MinikinFontFreeType(const std::shared_ptr<std::vector<uint8_t>>& fontData, float size);
    ~MinikinFontFreeType() override;

    float GetHorizontalAdvance(uint32_t glyph_id, const minikin::MinikinPaint& paint,
                               minikin::FontFakery fakery, bool isRtl) override;

    void GetBounds(minikin::MinikinRect* bounds, uint32_t glyph_id,
                   const minikin::MinikinPaint& paint, minikin::FontFakery fakery,
                   bool isRtl) override;

    const void* GetFontData() const override { return mFontData->data(); }
    size_t GetFontSize() const override { return mFontData->size(); }

    FT_Face GetFace() const { return mFace; }

private:
    std::shared_ptr<std::vector<uint8_t>> mFontData;
    float mSize;

    FT_Library mLibrary = nullptr;
    FT_Face mFace = nullptr;
};
```

```cpp
#include "TextRendererMinikin.h"

using namespace minikin;

TextRendererMinikin::TextRendererMinikin(sk_sp<GrDirectContext> grCtx, int width, int height)
    : grContext(grCtx), fontSize(40.0f) {

    SkImageInfo info = SkImageInfo::Make(width, height, kRGBA_8888_SkColorType, kPremul_SkAlphaType);
    surface = SkSurface::MakeRenderTarget(grContext.get(), SkBudgeted::kNo, info);
    surface->getCanvas()->clear(SK_ColorWHITE);
}

TextRendererMinikin::~TextRendererMinikin() {}

bool TextRendererMinikin::loadFont(const uint8_t* fontData, size_t size, float sizePt) {
    fontSize = sizePt;
    minikinFont = std::make_shared<MinikinFontFreeType>(fontData, fontSize);
    auto family = std::make_shared<FontFamily>(FontStyle(), std::vector<std::shared_ptr<MinikinFont>>{minikinFont});
    fontCollection = std::make_shared<FontCollection>(std::vector<std::shared_ptr<FontFamily>>{family});
    return true;
}

void TextRendererMinikin::drawText(const std::u16string& text, float x, float y) {
    if (!minikinFont || !fontCollection) return;

    MinikinPaint paint;
    paint.font = minikinFont;
    paint.size = fontSize;

    Layout layout;
    layout.doLayout(fontCollection.get(), text.c_str(), 0, text.size(), Bidi::LTR, paint, nullptr);

    FT_Face face = static_cast<MinikinFontFreeType*>(minikinFont.get())->GetFTFace();
    SkCanvas* canvas = surface->getCanvas();

    for (size_t i = 0; i < layout.nGlyphs(); ++i) {
        uint32_t glyphId = layout.getGlyphId(i);
        float dx = layout.getX(i);
        float dy = layout.getY(i);

        if (FT_Load_Glyph(face, glyphId, FT_LOAD_RENDER)) continue;

        FT_GlyphSlot g = face->glyph;
        FT_Bitmap& bmp = g->bitmap;

        SkBitmap skBmp;
        skBmp.allocPixels(SkImageInfo::Make(bmp.width, bmp.rows, kAlpha_8_SkColorType, kUnpremul_SkAlphaType));
        for (int row = 0; row < bmp.rows; ++row) {
            memcpy(skBmp.getAddr(0, row), bmp.buffer + row * bmp.pitch, bmp.width);
        }
        skBmp.setImmutable();

        SkPaint skPaint;
        skPaint.setColor(SK_ColorBLACK);

        SkScalar gx = x + dx + g->bitmap_left;
        SkScalar gy = y - g->bitmap_top;
        canvas->drawBitmap(skBmp, gx, gy, &skPaint);
    }
}

void TextRendererMinikin::saveToPng(const char* filename) {
    sk_sp<SkImage> image = surface->makeImageSnapshot();
    sk_sp<SkData> png = image->encodeToData(SkEncodedImageFormat::kPNG, 100);
    FILE* f = fopen(filename, "wb");
    if (f) {
        fwrite(png->data(), 1, png->size(), f);
        fclose(f);
    }
}

GLuint TextRendererMinikin::getTextureId() const {
    GrBackendTexture backendTex = surface->getBackendTexture(SkSurface::BackendHandleAccess::kFlushRead_BackendHandleAccess);
    GrGLTextureInfo info;
    if (backendTex.getGLTextureInfo(&info)) {
        return info.fID;
    }
    return 0;
}
```

```cpp
// MinikinFontFreeType.cpp
#include "MinikinFontFreeType.h"
#include <log/log.h>

MinikinFontFreeType::MinikinFontFreeType(const std::string& filePath, int ttcIndex)
    : mFilePath(filePath) {
    if (FT_Init_FreeType(&mLibrary)) {
        ALOGE("Failed to init FreeType");
        return;
    }

    if (FT_New_Face(mLibrary, mFilePath.c_str(), ttcIndex, &mFace)) {
        ALOGE("Failed to load font face from %s", mFilePath.c_str());
        FT_Done_FreeType(mLibrary);
        mLibrary = nullptr;
        mFace = nullptr;
    }
}

MinikinFontFreeType::~MinikinFontFreeType() {
    if (mFace) FT_Done_Face(mFace);
    if (mLibrary) FT_Done_FreeType(mLibrary);
}

float MinikinFontFreeType::GetHorizontalAdvance(uint32_t glyph_id, float size, bool isRtl) {
    if (!mFace) return 0.0f;

    FT_Set_Pixel_Sizes(mFace, 0, static_cast<FT_UInt>(size));
    if (FT_Load_Glyph(mFace, glyph_id, FT_LOAD_DEFAULT)) return 0.0f;

    return static_cast<float>(mFace->glyph->advance.x) / 64.0f;
}

void MinikinFontFreeType::GetBounds(minikin::MinikinRect* bounds, uint32_t glyph_id, float size, bool isRtl) {
    if (!mFace) return;

    FT_Set_Pixel_Sizes(mFace, 0, static_cast<FT_UInt>(size));
    if (FT_Load_Glyph(mFace, glyph_id, FT_LOAD_DEFAULT)) return;

    FT_GlyphSlot g = mFace->glyph;
    bounds->xMin = g->metrics.horiBearingX / 64.0f;
    bounds->xMax = (g->metrics.horiBearingX + g->metrics.width) / 64.0f;
    bounds->yMin = (g->metrics.horiBearingY - g->metrics.height) / 64.0f;
    bounds->yMax = g->metrics.horiBearingY / 64.0f;
}

minikin::Glyph MinikinFontFreeType::GetGlyph(uint32_t codepoint, minikin::FontStyle style) {
    if (!mFace) return 0;
    return FT_Get_Char_Index(mFace, codepoint);
}
```

```cpp
// MinikinFontFreeType.h
#pragma once

#include <minikin/MinikinFont.h>
#include <ft2build.h>
#include FT_FREETYPE_H

class MinikinFontFreeType : public minikin::MinikinFont {
public:
    MinikinFontFreeType(const std::string& filePath, int ttcIndex = 0);

    ~MinikinFontFreeType() override;

    float GetHorizontalAdvance(uint32_t glyph_id, float size, bool isRtl = false) override;

    void GetBounds(minikin::MinikinRect* bounds, uint32_t glyph_id, float size, bool isRtl = false) override;

    minikin::Glyph GetGlyph(uint32_t codepoint, minikin::FontStyle style) override;

    FT_Face getFace() const { return mFace; }

private:
    std::string mFilePath;
    FT_Library mLibrary = nullptr;
    FT_Face mFace = nullptr;
};
```