```cpp
// File: native_renderer.cpp

#include <jni.h>
#include <android/native_window_jni.h>
#include <android/log.h>
#include <EGL/egl.h>
#include <GLES3/gl32.h>

#include "include/core/SkSurface.h"
#include "include/core/SkCanvas.h"
#include "include/core/SkPaint.h"
#include "include/core/SkColorSpace.h"
#include "include/gpu/ganesh/SkSurfaceGanesh.h"
#include "include/gpu/ganesh/gl/GrGLInterface.h"
#include "include/gpu/ganesh/gl/GrGLDirectContext.h"
#include "include/gpu/ganesh/gl/GrGLFramebufferInfo.h"
#include "include/gpu/ganesh/GrBackendSurface.h"

#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, "SkiaExample", __VA_ARGS__)

static EGLDisplay eglDisplay;
static EGLContext eglContext;
static EGLSurface eglSurface;
static sk_sp<SkSurface> skSurface;
static sk_sp<GrDirectContext> grContext;

extern "C"
JNIEXPORT void JNICALL
Java_com_example_helloskia_NativeRenderer_render(JNIEnv* env, jobject thiz, jobject surface, jint width, jint height) {
    ANativeWindow* window = ANativeWindow_fromSurface(env, surface);

    // EGL setup
    eglDisplay = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    eglInitialize(eglDisplay, nullptr, nullptr);

    EGLint configAttribs[] = {
        EGL_RENDERABLE_TYPE, EGL_OPENGL_ES3_BIT,
        EGL_SURFACE_TYPE, EGL_WINDOW_BIT,
        EGL_RED_SIZE, 8,
        EGL_GREEN_SIZE, 8,
        EGL_BLUE_SIZE, 8,
        EGL_ALPHA_SIZE, 8,
        EGL_DEPTH_SIZE, 0,
        EGL_STENCIL_SIZE, 8,
        EGL_NONE
    };

    EGLConfig config;
    EGLint numConfigs;
    eglChooseConfig(eglDisplay, configAttribs, &config, 1, &numConfigs);

    EGLint contextAttribs[] = {
        EGL_CONTEXT_CLIENT_VERSION, 3,
        EGL_NONE
    };
    eglContext = eglCreateContext(eglDisplay, config, EGL_NO_CONTEXT, contextAttribs);
    eglSurface = eglCreateWindowSurface(eglDisplay, config, window, nullptr);
    eglMakeCurrent(eglDisplay, eglSurface, eglSurface, eglContext);

    // Skia Ganesh setup
    auto interface = GrGLMakeNativeInterface();
    grContext = GrDirectContexts::MakeGL(interface);

    GLint fbo;
    glGetIntegerv(GL_FRAMEBUFFER_BINDING, &fbo);

    GrGLFramebufferInfo fbInfo;
    fbInfo.fFBOID = (GrGLuint)fbo;
    fbInfo.fFormat = GL_RGBA8;

    GrBackendRenderTarget backendRT(width, height, 0, 8, fbInfo);

    SkColorType colorType = kRGBA_8888_SkColorType;
    skSurface = SkSurfaces::WrapBackendRenderTarget(
        grContext.get(),
        backendRT,
        kBottomLeft_GrSurfaceOrigin,
        colorType,
        SkColorSpace::MakeSRGB()
    );

    SkCanvas* canvas = skSurface->getCanvas();
    canvas->clear(SK_ColorBLUE);

    SkPaint paint;
    paint.setColor(SK_ColorYELLOW);
    canvas->drawCircle(100, 100, 50, paint);

    SkSurface::FlushInfo flushInfo;
    skSurface->flush(flushInfo);
    eglSwapBuffers(eglDisplay, eglSurface);

    ANativeWindow_release(window);
}



```