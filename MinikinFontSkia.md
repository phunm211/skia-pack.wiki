```cpp
#pragma once

#include "minikin/MinikinFont.h"
#include "include/core/SkTypeface.h"

// Optional: nếu bạn dùng variation fonts
#include "minikin/FontVariation.h"

class MinikinFontSkia : public minikin::MinikinFont {
public:
    MinikinFontSkia(sk_sp<SkTypeface> typeface,
                    const std::string& path = "",
                    int ttcIndex = 0,
                    const minikin::FontVariation& variation = {})
        : mTypeface(std::move(typeface)),
          mFontPath(path),
          mTtcIndex(ttcIndex),
          mVariation(variation) {}

    ~MinikinFontSkia() override = default;

    float GetHorizontalAdvance(uint32_t glyph_id, const minikin::MinikinPaint& paint) const override;

    void GetBounds(minikin::MinikinRect* out, uint32_t glyph_id,
                   const minikin::MinikinPaint& paint) const override;

    bool GetGlyph(uint32_t codepoint, uint32_t* glyph_id) const override;

    FontMetrics GetFontMetrics() const override;

    std::string GetFontPath() const override { return mFontPath; }

    int GetFontIndex() const override { return mTtcIndex; }

    const minikin::FontVariation& GetVariationAxes() const override { return mVariation; }

private:
    sk_sp<SkTypeface> mTypeface;
    std::string mFontPath;
    int mTtcIndex;
    minikin::FontVariation mVariation;
};
```

```cpp
#include "MinikinFontSkia.h"

#include "include/core/SkFont.h"
#include "include/core/SkFontMetrics.h"

float MinikinFontSkia::GetHorizontalAdvance(uint32_t glyph_id, const minikin::MinikinPaint& paint) const {
    SkFont font(mTypeface, paint.size);
    font.setScaleX(paint.scaleX);
    font.setSkewX(paint.skewX);

    SkScalar advance;
    font.getWidths(&glyph_id, 1, &advance);
    return advance;
}

void MinikinFontSkia::GetBounds(minikin::MinikinRect* out, uint32_t glyph_id,
                                const minikin::MinikinPaint& paint) const {
    SkFont font(mTypeface, paint.size);
    font.setScaleX(paint.scaleX);
    font.setSkewX(paint.skewX);

    SkRect bounds;
    font.getBounds(&glyph_id, 1, &bounds, nullptr);
    out->set(bounds.left(), bounds.top(), bounds.right(), bounds.bottom());
}

bool MinikinFontSkia::GetGlyph(uint32_t codepoint, uint32_t* glyph_id) const {
    *glyph_id = mTypeface->unicharToGlyph(codepoint);
    return *glyph_id != 0;
}

minikin::MinikinFont::FontMetrics MinikinFontSkia::GetFontMetrics() const {
    SkFont font(mTypeface);
    SkFontMetrics metrics;
    font.getMetrics(&metrics);

    FontMetrics result;
    result.fTop = metrics.fTop;
    result.fBottom = metrics.fBottom;
    result.fAscent = metrics.fAscent;
    result.fDescent = metrics.fDescent;
    result.fLeading = metrics.fLeading;
    return result;
}
```

```cpp
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>
#include <cstdio>

// Trả về con trỏ bộ nhớ chứa nội dung font và kích thước font (outSize)
// Caller phải gọi munmap sau khi dùng xong
const void* LoadFontFromFile(const char* path, size_t* outSize, void** mappedPtr) {
    int fd = open(path, O_RDONLY);
    if (fd < 0) {
        perror("open");
        return nullptr;
    }

    off_t length = lseek(fd, 0, SEEK_END);
    if (length == -1) {
        perror("lseek");
        close(fd);
        return nullptr;
    }

    lseek(fd, 0, SEEK_SET);
    void* buffer = mmap(nullptr, length, PROT_READ, MAP_PRIVATE, fd, 0);
    close(fd);

    if (buffer == MAP_FAILED) {
        perror("mmap");
        return nullptr;
    }

    *outSize = static_cast<size_t>(length);
    *mappedPtr = buffer;
    return buffer;
}
```