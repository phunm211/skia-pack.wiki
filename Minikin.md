```cpp
// MainExample.cpp - render text to screen using Skia + Minikin on Android

#include <android/native_window_jni.h> #include <EGL/egl.h> #include <GLES3/gl3.h> #include "include/core/SkCanvas.h" #include "include/core/SkSurface.h" #include "include/gpu/GrDirectContext.h" #include "include/gpu/gl/GrGLInterface.h" #include "include/core/SkFont.h" #include "include/core/SkPaint.h" #include "include/core/SkTextBlob.h" #include "minikin/Layout.h" #include "minikin/FontCollection.h" #include "minikin/MinikinFontSkia.h" #include <dirent.h>

using namespace minikin;

// Helper to load fonts from /system/fonts std::shared_ptr<FontCollection> createFontCollection() { std::vector<std::shared_ptr<MinikinFont>> minikinFonts; DIR* dir = opendir("/system/fonts"); if (dir) { struct dirent* ent; while ((ent = readdir(dir)) != nullptr) { std::string path = std::string("/system/fonts/") + ent->d_name; sk_sp<SkData> data = SkData::MakeFromFileName(path.c_str()); if (data) { sk_sp<SkTypeface> typeface = SkTypeface::MakeFromData(data); if (typeface) { minikinFonts.push_back(std::make_shared<MinikinFontSkia>(typeface)); } } } closedir(dir); } return std::make_shared<FontCollection>(std::move(minikinFonts)); }

void renderTextToScreen(ANativeWindow* window) { // EGL setup EGLDisplay display = eglGetDisplay(EGL_DEFAULT_DISPLAY); eglInitialize(display, nullptr, nullptr); EGLConfig config; EGLint numConfigs; EGLint attribs[] = { EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT, EGL_SURFACE_TYPE, EGL_WINDOW_BIT, EGL_RED_SIZE, 8, EGL_GREEN_SIZE, 8, EGL_BLUE_SIZE, 8, EGL_ALPHA_SIZE, 8, EGL_NONE }; eglChooseConfig(display, attribs, &config, 1, &numConfigs); EGLSurface surface = eglCreateWindowSurface(display, config, window, nullptr); EGLint ctxAttribs[] = { EGL_CONTEXT_CLIENT_VERSION, 3, EGL_NONE }; EGLContext context = eglCreateContext(display, config, EGL_NO_CONTEXT, ctxAttribs); eglMakeCurrent(display, surface, surface, context);

// Skia GPU context
auto interface = GrGLMakeNativeInterface();
sk_sp<GrDirectContext> grContext = GrDirectContext::MakeGL(interface);

// Skia render target
GLint fb;
glGetIntegerv(GL_FRAMEBUFFER_BINDING, &fb);
GrGLFramebufferInfo fbInfo;
fbInfo.fFBOID = (GrGLuint)fb;
fbInfo.fFormat = GL_RGBA8;

int width, height;
eglQuerySurface(display, surface, EGL_WIDTH, &width);
eglQuerySurface(display, surface, EGL_HEIGHT, &height);

GrBackendRenderTarget backendRenderTarget(width, height, 0, 0, fbInfo);
SkSurfaceProps props;
sk_sp<SkSurface> skSurface = SkSurface::MakeFromBackendRenderTarget(
    grContext.get(), backendRenderTarget, kBottomLeft_GrSurfaceOrigin,
    kRGBA_8888_SkColorType, nullptr, &props);

SkCanvas* canvas = skSurface->getCanvas();
canvas->clear(SK_ColorWHITE);

// Minikin layout
std::u16string text = u"Hello 世界! مرحبا 🌍";
std::shared_ptr<FontCollection> collection = createFontCollection();
MinikinPaint minikinPaint;
minikinPaint.size = 64.0f;
Layout layout;
layout.doLayout(text, 0, text.size(), Bidi::LTR, collection, minikinPaint);

// Draw glyphs using Skia
SkPaint paint;
paint.setColor(SK_ColorBLACK);
for (size_t i = 0; i < layout.nGlyphs(); ++i) {
    uint16_t glyph = layout.getGlyphId(i);
    float x = layout.getX(i);
    float y = layout.getY(i);
    canvas->drawGlyphs(1, &glyph, &x, &y, SkFont(nullptr, 64), paint);
}

// Present
canvas->flush();
grContext->flush();
eglSwapBuffers(display, surface);

}

```