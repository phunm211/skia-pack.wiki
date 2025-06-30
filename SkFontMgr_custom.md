```cpp
#ifndef SK_FONTMGR_CUSTOMFROMFILE_H
#define SK_FONTMGR_CUSTOMFROMFILE_H

#include "include/core/SkFontMgr.h"
#include "include/core/SkStream.h"
#include "include/core/SkTypeface.h"
#include "include/private/base/SkOnce.h"
#include "include/private/base/SkTemplates.h"
#include <string>
#include <vector>

class SkFontMgr_CustomFromFile : public SkFontMgr {
public:
    static sk_sp<SkFontMgr> Make(const char* fontFilePath) {
        sk_sp<SkData> data = LoadFontFromFile(fontFilePath);
        if (!data) return nullptr;

        return sk_sp<SkFontMgr>(new SkFontMgr_CustomFromFile(std::move(data)));
    }

protected:
    int onCount() const override { return 1; }

    sk_sp<SkTypeface> onMakeTypeface(int index) const override {
        if (index != 0) return nullptr;
        return SkTypeface::MakeFromData(fFontData);
    }

    sk_sp<SkTypeface> onMatchFamilyStyle(const char familyName[],
                                         const SkFontStyle& style) const override {
        return SkTypeface::MakeFromData(fFontData);
    }

    sk_sp<SkTypeface> onMatchFamilyStyleCharacter(const char familyName[],
                                                  const SkFontStyle& style,
                                                  const char* bcp47[], int bcp47Count,
                                                  SkUnichar character) const override {
        return SkTypeface::MakeFromData(fFontData);
    }

    sk_sp<SkTypeface> onMakeFromData(sk_sp<SkData> data, int ttcIndex) const override {
        return SkTypeface::MakeFromData(std::move(data), ttcIndex);
    }

    sk_sp<SkTypeface> onMakeFromStreamIndex(std::unique_ptr<SkStreamAsset> stream,
                                            int ttcIndex) const override {
        return SkTypeface::MakeFromStream(std::move(stream), ttcIndex);
    }

    sk_sp<SkTypeface> onMakeFromStreamArgs(std::unique_ptr<SkStreamAsset> stream,
                                           const SkFontArguments& args) const override {
        return SkTypeface::MakeFromStream(std::move(stream), args);
    }

    sk_sp<SkTypeface> onMakeFromFile(const char path[], int ttcIndex) const override {
        auto data = LoadFontFromFile(path);
        return data ? SkTypeface::MakeFromData(data, ttcIndex) : nullptr;
    }

private:
    explicit SkFontMgr_CustomFromFile(sk_sp<SkData> data) : fFontData(std::move(data)) {}

    static sk_sp<SkData> LoadFontFromFile(const char* path) {
        FILE* fp = fopen(path, "rb");
        if (!fp) return nullptr;

        fseek(fp, 0, SEEK_END);
        size_t size = ftell(fp);
        rewind(fp);

        void* buffer = malloc(size);
        if (fread(buffer, 1, size, fp) != size) {
            fclose(fp);
            free(buffer);
            return nullptr;
        }

        fclose(fp);
        return SkData::MakeFromMalloc(buffer, size);
    }

    sk_sp<SkData> fFontData;
};

#endif // SK_FONTMGR_CUSTOMFROMFILE_H
```