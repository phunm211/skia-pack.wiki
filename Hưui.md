```cpp
include <jni.h>
#include <android/native_window_jni.h>
#include <android/native_window.h>
#include <EGL/egl.h>
#include <utils/StrongPointer.h>
#include <hwui/Canvas.h>
#include <renderthread/RenderThread.h>
#include <renderthread/RenderProxy.h>
#include <renderthread/DisplayListRenderer.h>
#include <renderthread/RenderNode.h>
#include <log/log.h>

using namespace android;
using namespace android::uirenderer;
using namespace android::uirenderer::renderthread;

#define LOG_TAG "HwuiNative"
#define ALOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)

// Global state
static ANativeWindow* gNativeWindow = nullptr;
static EGLDisplay gEglDisplay = EGL_NO_DISPLAY;
static std::unique_ptr<RenderProxy> gRenderProxy;
static sp<RenderNode> gRenderNode;
static int gWidth = 0, gHeight = 0;

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeInit(JNIEnv* env, jobject /*thiz*/, jobject surface) {
    gNativeWindow = ANativeWindow_fromSurface(env, surface);
    if (!gNativeWindow) {
        ALOGI("Failed to get native window");
        return;
    }

    gWidth = ANativeWindow_getWidth(gNativeWindow);
    gHeight = ANativeWindow_getHeight(gNativeWindow);
    ALOGI("Window size: %d x %d", gWidth, gHeight);

    // EGL display (optional)
    gEglDisplay = eglGetDisplay(EGL_DEFAULT_DISPLAY);
    if (gEglDisplay == EGL_NO_DISPLAY) {
        ALOGI("Failed to get EGL display");
        return;
    }
    eglInitialize(gEglDisplay, nullptr, nullptr);
    ALOGI("EGL initialized");

    // Create RenderNode
    gRenderNode = RenderNode::create();
    gRenderNode->mutateStagingProperties().setLeftTopRightBottom(0, 0, gWidth, gHeight);
    gRenderNode->setPropertyFieldsDirty(RenderNode::ALL_PROPERTIES);

    // Create RenderProxy
    gRenderProxy = std::make_unique<RenderProxy>(false, gRenderNode.get(), gNativeWindow);
    gRenderProxy->initialize();
    ALOGI("RenderProxy initialized");
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeRender(JNIEnv* env, jobject /*thiz*/, jstring text) {
    if (!gRenderProxy || !gRenderNode) return;

    const char* utfText = env->GetStringUTFChars(text, nullptr);

    DisplayListRenderer renderer;
    renderer.setViewport(gWidth, gHeight);
    renderer.setHighContrastText(false);
    renderer.drawColor(0xFFFFFFFF, SkBlendMode::kSrcOver);  // White background

    SkPaint paint;
    paint.setColor(SK_ColorBLACK);
    paint.setAntiAlias(true);
    paint.setTextSize(48);
    renderer.drawText(utfText, 50, 100, paint);

    gRenderNode->setDisplayList(renderer.finishRecording());
    gRenderProxy->syncAndDrawFrame();

    env->ReleaseStringUTFChars(text, utfText);
    ALOGI("Rendered text");
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeDestroy(JNIEnv* /*env*/, jobject /*thiz*/) {
    if (gRenderProxy) {
        gRenderProxy.reset();
    }
    if (gNativeWindow) {
        ANativeWindow_release(gNativeWindow);
        gNativeWindow = nullptr;
    }
    gRenderNode.clear();
    ALOGI("Cleaned up");
}

```