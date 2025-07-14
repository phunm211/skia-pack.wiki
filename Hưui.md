<p>Cảm ơn bạn đã làm rõ. Vậy mục tiêu là:</p>
<hr />
<h2>🎯 <strong>Vẽ chữ bằng <code>libhwui</code> lên OpenGL context (GrGLInterface / GPU) trong Android Native</strong></h2>
<p><code>libhwui</code> là thư viện đồ họa cấp cao trong Android dùng để:</p>
<ul>
<li>Quản lý context GPU (Skia + OpenGL thông qua Ganesh)</li>
<li>Vẽ <code>RenderNode</code>, <code>Canvas</code>, <code>DisplayList</code></li>
<li>Tích hợp <code>Minikin</code> để vẽ text</li>
</ul>
<hr />
<h3>✅ Tổng quan cách thực hiện</h3>

Bước | Mô tả
-- | --
1 | Tạo EGL + OpenGL context
2 | Tạo RenderProxy hoặc HwuiRenderer từ libhwui
3 | Sử dụng Canvas từ RenderNode hoặc SkiaCanvasProxy
4 | Tạo FontCollection (Minikin) để vẽ chữ
5 | Gọi canvas->drawText(...) hoặc drawGlyphs(...)
6 | Gửi Frame đến GPU bằng RenderProxy::draw()


<hr />
<h3>🧪 Ví dụ đơn giản dùng <code>HwuiRenderer</code> (render ra EGL surface)</h3>
<pre><code class="language-cpp">#include &lt;android/log.h&gt;
#include &lt;android/native_window_jni.h&gt;
#include &lt;ui/GraphicBuffer.h&gt;
#include &lt;hwui/HwuiRenderer.h&gt;
#include &lt;hwui/RenderNode.h&gt;
#include &lt;hwui/Canvas.h&gt;
#include &lt;system/graphics.h&gt;

#define LOG_TAG &quot;HWUI_TEXT&quot;
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)

using namespace android;

void renderTextToSurface(ANativeWindow* window) {
    LOGI(&quot;Begin rendering text with HWUI...&quot;);

    sp&lt;RenderNode&gt; renderNode = RenderNode::create();
    renderNode-&gt;mutateStagingProperties().setLeftTopRightBottom(0, 0, 1080, 1920);
    renderNode-&gt;setPropertyFieldsDirty(RenderNode::X | RenderNode::Y | RenderNode::WIDTH | RenderNode::HEIGHT);

    Canvas* canvas = renderNode-&gt;start(1080, 1920);

    SkPaint paint;
    paint.setColor(SK_ColorBLACK);
    paint.setTextSize(64);
    canvas-&gt;drawColor(SK_ColorWHITE);
    canvas-&gt;drawText(&quot;Xin chào HWUI!&quot;, 0, 200, paint);
    renderNode-&gt;end(canvas);

    HwuiRenderer renderer(window);
    renderer.setContentDrawBounds(0, 0, 1080, 1920);
    renderer.draw(renderNode.get());
    renderer.finish();

    LOGI(&quot;Text rendered.&quot;);
}
</code></pre>
<hr />
<h3>📌 Ghi chú:</h3>
<ul>
<li>Bạn <strong>không cần tự khởi tạo EGL</strong> nếu dùng <code>ANativeWindow</code> từ Java (ví dụ <code>SurfaceView</code>)</li>
<li>Nếu muốn render lên FBO riêng, bạn phải <strong>hack thêm layer</strong> trong <code>HwuiRenderer</code></li>
</ul>
<hr />
<h3>📦 Build cần:</h3>
<p><code>Android.bp</code>:</p>
<pre><code class="language-bp">cc_binary {
    name: &quot;test_hwui_text&quot;,
    srcs: [&quot;main.cpp&quot;],
    shared_libs: [
        &quot;libhwui&quot;,
        &quot;liblog&quot;,
        &quot;libandroid&quot;,
        &quot;libEGL&quot;,
        &quot;libGLESv2&quot;,
        &quot;libskia&quot;,
        &quot;libutils&quot;,
        &quot;libcutils&quot;,
    ],
}
</code></pre>
<hr />
<h3>🔧 Nếu bạn cần render ra texture riêng:</h3>
<p>Bạn phải:</p>
<ol>
<li>Tạo <code>GraphicBuffer</code> có backing là OpenGL</li>
<li>Dùng <code>ANativeWindow_fromSurfaceTexture()</code> để wrap vào <code>HwuiRenderer</code></li>
<li>Gọi <code>renderer.draw(...)</code></li>
<li>Sau đó <code>glReadPixels</code> để dump ra raw file</li>
</ol>
<hr />
<p>Bạn muốn mình viết bản đầy đủ <strong>render text bằng HWUI ra texture OpenGL</strong> rồi <strong>dump ra file raw</strong> không?</p>
