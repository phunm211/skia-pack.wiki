```cpp
#pragma once

#include "include/core/SkFontMgr.h"
#include "include/core/SkTypeface.h"
#include "include/core/SkData.h"
#include "include/core/SkStream.h"
#include "include/core/SkFontStyle.h"

class SkFontMgr_CustomMinimal : public SkFontMgr {
public:
    explicit SkFontMgr_CustomMinimal(const char* fontPath) {
        sk_sp<SkData> data = SkData::MakeFromFileName(fontPath);
        if (data) {
            fTypeface = SkTypeface::MakeFromData(data, 0);
        }
    }

protected:
    int onCountFamilies() const override {
        return fTypeface ? 1 : 0;
    }

    void onGetFamilyName(int index, SkString* familyName) const override {
        if (fTypeface && index == 0) {
            *familyName = "CustomFont";
        }
    }

    SkFontStyleSet* onCreateStyleSet(int index) const override {
        class SingleFontStyleSet : public SkFontStyleSet {
        public:
            explicit SingleFontStyleSet(sk_sp<SkTypeface> tf) : fTypeface(std::move(tf)) {}

            int count() const override { return 1; }

            void getStyle(int index, SkFontStyle* style, SkString* name) const override {
                if (index == 0 && fTypeface) {
                    *style = fTypeface->fontStyle();
                    *name = "Regular";
                }
            }

            SkTypeface* createTypeface(int index) const override {
                return index == 0 ? SkRef(fTypeface.get()) : nullptr;
            }

            SkTypeface* matchStyle(const SkFontStyle& style) const override {
                return SkRef(fTypeface.get());
            }

        private:
            sk_sp<SkTypeface> fTypeface;
        };

        if (fTypeface && index == 0) {
            return new SingleFontStyleSet(fTypeface);
        }
        return nullptr;
    }

    SkFontStyleSet* onMatchFamily(const char familyName[]) const override {
        if (fTypeface && strcmp(familyName, "CustomFont") == 0) {
            return this->onCreateStyleSet(0);
        }
        return nullptr;
    }

    sk_sp<SkTypeface> onMatchFamilyStyle(const char familyName[], const SkFontStyle& style) const override {
        if (fTypeface && strcmp(familyName, "CustomFont") == 0) {
            return fTypeface;
        }
        return nullptr;
    }

    sk_sp<SkTypeface> onMatchFamilyStyleCharacter(
        const char familyName[], const SkFontStyle& style,
        const char* const* bcp47, int bcp47Count, SkUnichar character) const override {
        return onMatchFamilyStyle(familyName, style);
    }

    sk_sp<SkTypeface> onMakeFromData(sk_sp<SkData> data, int ttcIndex) const override {
        return SkTypeface::MakeFromData(std::move(data), ttcIndex);
    }

    sk_sp<SkTypeface> onMakeFromStreamIndex(std::unique_ptr<SkStreamAsset> stream, int ttcIndex) const override {
        return SkTypeface::MakeFromStream(std::move(stream), ttcIndex);
    }

    sk_sp<SkTypeface> onMakeFromStreamArgs(std::unique_ptr<SkStreamAsset> stream, const SkFontArguments& args) const override {
        return SkTypeface::MakeFromStream(std::move(stream), args.getCollectionIndex());
    }

    sk_sp<SkTypeface> onMakeFromFile(const char path[], int ttcIndex) const override {
        return SkTypeface::MakeFromFile(path, ttcIndex);
    }

    sk_sp<SkTypeface> onLegacyMakeTypeface(const char familyName[], SkFontStyle style) const override {
        return onMatchFamilyStyle(familyName, style);
    }

private:
    sk_sp<SkTypeface> fTypeface;
};
```