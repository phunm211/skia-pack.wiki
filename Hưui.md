```cpp
#include <EGL/egl.h>
#include <EGL/eglext.h>
#include <android/native_window_jni.h>

#include <gui/Surface.h>
#include <renderthread/RenderProxy.h>
#include <renderthread/RenderThread.h>
#include <hwui/Canvas.h>
#include <hwui/RenderNode.h>
#include <hwui/Paint.h>
#include <hwui/Typeface.h>

using namespace android;

static sp<RenderNode> gRenderNode;
static std::unique_ptr<renderthread::RenderProxy> gRenderProxy;

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeInit(JNIEnv* env, jobject thiz, jobject surface) {
    ANativeWindow* window = ANativeWindow_fromSurface(env, surface);
    sp<Surface> androidSurface = sp<Surface>::fromWindow(window);

    gRenderNode = RenderNode::create("HwuiRenderNode");
    gRenderNode->mutateStagingProperties().setLeftTopRightBottom(0, 0, 1080, 1920);
    gRenderNode->mutateStagingProperties().setClipToBounds(false);
    gRenderNode->setPropertyFieldsDirty(RenderNode::GENERIC);

    gRenderProxy = std::make_unique<renderthread::RenderProxy>(false, gRenderNode.get(), androidSurface);
    gRenderProxy->initialize();
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeRender(JNIEnv* env, jobject thiz) {
    DisplayListCanvas* canvas = gRenderNode->start(1080, 1920);

    // Set background
    android::Paint bgPaint;
    bgPaint.setColor(0xFF000000);  // black
    canvas->drawRect(0, 0, 1080, 1920, bgPaint);

    // Draw text with android::Paint
    android::Paint paint;
    paint.setColor(0xFFFFFFFF);  // white
    paint.setTextSize(64.0f);
    paint.setAntiAlias(true);

    sp<android::Typeface> typeface = android::Typeface::create("sans-serif", Typeface::STYLE_NORMAL);
    paint.setTypeface(typeface.get());

    canvas->drawText(u"Hello from libhwui!", 0, 200, paint);

    gRenderNode->end(canvas);
    gRenderProxy->syncAndDraw();
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_hwuirenderer_NativeRenderer_nativeDestroy(JNIEnv* env, jobject thiz) {
    gRenderProxy.reset();
    gRenderNode.clear();
}

```