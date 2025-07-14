```cpp
#include <android/log.h>
#include <android/native_window_jni.h>
#include <ui/GraphicBuffer.h>
#include <hwui/HwuiRenderer.h>
#include <hwui/RenderNode.h>
#include <hwui/Canvas.h>
#include <system/graphics.h>

#define LOG_TAG "HWUI_TEXT"
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)

using namespace android;

void renderTextToSurface(ANativeWindow* window) {
    LOGI("Begin rendering text with HWUI...");

    sp<RenderNode> renderNode = RenderNode::create();
    renderNode->mutateStagingProperties().setLeftTopRightBottom(0, 0, 1080, 1920);
    renderNode->setPropertyFieldsDirty(RenderNode::X | RenderNode::Y | RenderNode::WIDTH | RenderNode::HEIGHT);

    Canvas* canvas = renderNode->start(1080, 1920);

    SkPaint paint;
    paint.setColor(SK_ColorBLACK);
    paint.setTextSize(64);
    canvas->drawColor(SK_ColorWHITE);
    canvas->drawText("Xin chào HWUI!", 0, 200, paint);
    renderNode->end(canvas);

    HwuiRenderer renderer(window);
    renderer.setContentDrawBounds(0, 0, 1080, 1920);
    renderer.draw(renderNode.get());
    renderer.finish();

    LOGI("Text rendered.");
}
```