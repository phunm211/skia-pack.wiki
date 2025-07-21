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