```cpp
#include <jni.h>
#include <android/native_window_jni.h>
#include <android/log.h>
#include <media/NdkMediaCodec.h>
#include <media/NdkMediaExtractor.h>
#include <atomic>

#define TAG "AsyncDecoder"
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO , TAG, __VA_ARGS__)
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, TAG, __VA_ARGS__)

/* ---------- Cấu trúc giữ trạng thái ---------- */
struct DecoderCtx {
    AMediaExtractor  *extractor  = nullptr;
    AMediaCodec      *codec      = nullptr;
    ANativeWindow    *window     = nullptr;
    std::atomic<bool> sawInputEOS  {false};
    std::atomic<bool> sawOutputEOS {false};
};

/* ---------- Callback bất đồng bộ ---------- */
static void onInput(AMediaCodec *codec, void *user, int32_t index) {
    auto *ctx = static_cast<DecoderCtx*>(user);
    if (ctx->sawInputEOS) return;

    size_t bufSize = 0;
    uint8_t *buf = AMediaCodec_getInputBuffer(codec, index, &bufSize);
    if (!buf) { LOGE("null input buf"); return; }

    ssize_t sampleSize = AMediaExtractor_readSampleData(ctx->extractor, buf, bufSize);
    if (sampleSize < 0) {    // tới cuối file
        AMediaCodec_queueInputBuffer(codec, index, 0, 0, 0,
                                     AMEDIACODEC_BUFFER_FLAG_END_OF_STREAM);
        ctx->sawInputEOS = true;
        return;
    }

    int64_t  pts   = AMediaExtractor_getSampleTime(ctx->extractor);
    uint32_t flags = AMediaExtractor_getSampleFlags(ctx->extractor);
    AMediaCodec_queueInputBuffer(codec, index, 0, sampleSize, pts, flags);
    AMediaExtractor_advance(ctx->extractor);
}

static void onOutput(AMediaCodec *codec, void *user,
                     int32_t index, AMediaCodecBufferInfo *info) {
    auto *ctx = static_cast<DecoderCtx*>(user);
    // render=true: khung hình sẽ được đẩy lên Surface
    AMediaCodec_releaseOutputBuffer(codec, index, /*render*/ true);
    if (info->flags & AMEDIACODEC_BUFFER_FLAG_END_OF_STREAM) {
        ctx->sawOutputEOS = true;
        LOGI("Output EOS");
    }
}

static void onFormat(AMediaCodec*, void*, AMediaFormat *format) {
    LOGI("Format changed: %s", AMediaFormat_toString(format));
}

static void onError(AMediaCodec*, void*, media_status_t err) {
    LOGE("Codec error: %d", err);
}

/* ---------- Hàm tiện ích ---------- */
static DecoderCtx* createDecoder(const char *path, ANativeWindow *window) {
    auto *ctx = new DecoderCtx;
    ctx->window = window;

    /* 1. Extractor */
    ctx->extractor = AMediaExtractor_new();
    AMediaExtractor_setDataSource(ctx->extractor, path);
    // Tìm track video đầu tiên
    int numTracks = AMediaExtractor_getTrackCount(ctx->extractor);
    int videoTrack = -1;
    for (int i = 0; i < numTracks; ++i) {
        AMediaFormat *fmt = AMediaExtractor_getTrackFormat(ctx->extractor, i);
        const char   *mime = nullptr;
        AMediaFormat_getString(fmt, AMEDIAFORMAT_KEY_MIME, &mime);
        if (mime && !strncmp(mime, "video/", 6)) { videoTrack = i; break; }
        AMediaFormat_delete(fmt);
    }
    if (videoTrack < 0) { LOGE("No video track"); return nullptr; }
    AMediaExtractor_selectTrack(ctx->extractor, videoTrack);
    AMediaFormat *format = AMediaExtractor_getTrackFormat(ctx->extractor, videoTrack);

    /* 2. Codec */
    const char *mime = nullptr;
    AMediaFormat_getString(format, AMEDIAFORMAT_KEY_MIME, &mime);
    ctx->codec = AMediaCodec_createDecoderByType(mime);
    AMediaCodec_configure(ctx->codec, format, window, nullptr, 0);
    AMediaFormat_delete(format);

    /* 3. Đăng ký callback async */
    AMediaCodecOnAsyncNotifyCallback cb {
        .onAsyncInputAvailable  = onInput,
        .onAsyncOutputAvailable = onOutput,
        .onAsyncFormatChanged   = onFormat,
        .onAsyncError           = onError
    };
    AMediaCodec_setAsyncNotifyCallback(ctx->codec, cb, ctx);     // 1

    AMediaCodec_start(ctx->codec);
    return ctx;
}

static void destroyDecoder(DecoderCtx *ctx) {
    if (!ctx) return;
    if (ctx->codec)     { AMediaCodec_stop(ctx->codec);  AMediaCodec_delete(ctx->codec); }
    if (ctx->extractor) AMediaExtractor_delete(ctx->extractor);
    if (ctx->window)    ANativeWindow_release(ctx->window);
    delete ctx;
}

/* ---------- JNI ---------- */
extern "C" JNIEXPORT jlong JNICALL
Java_AsyncNativeDecoder_nativeCreate(JNIEnv *env, jobject /*thiz*/,
                                     jstring jPath, jobject jSurface) {
    const char *path = env->GetStringUTFChars(jPath, nullptr);
    ANativeWindow *win = ANativeWindow_fromSurface(env, jSurface);
    auto *ctx = createDecoder(path, win);
    env->ReleaseStringUTFChars(jPath, path);
    return reinterpret_cast<jlong>(ctx);
}

extern "C" JNIEXPORT void JNICALL
Java_AsyncNativeDecoder_nativeStart(JNIEnv *, jobject, jlong handle) {
    auto *ctx = reinterpret_cast<DecoderCtx*>(handle);
    if (!ctx) return;
    // Không làm gì thêm: mọi thứ đã chạy nhờ callback async
    LOGI("nativeStart(): decoding…");
}

extern "C" JNIEXPORT void JNICALL
Java_AsyncNativeDecoder_nativeStop(JNIEnv *, jobject, jlong handle) {
    auto *ctx = reinterpret_cast<DecoderCtx*>(handle);
    if (!ctx) return;
    AMediaCodec_flush(ctx->codec);           // có thể play lại
    ctx->sawInputEOS  = false;
    ctx->sawOutputEOS = false;
}

extern "C" JNIEXPORT void JNICALL
Java_AsyncNativeDecoder_nativeRelease(JNIEnv *, jobject, jlong handle) {
    destroyDecoder(reinterpret_cast<DecoderCtx*>(handle));
}
```