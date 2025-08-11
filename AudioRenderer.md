```cpp
#pragma once
#include <media/NdkMediaCodec.h>
#include <media/NdkMediaExtractor.h>
#include <atomic>
#include <mutex>
#include <condition_variable>
#include <chrono>

class AudioRenderer {
public:
    AudioRenderer();
    ~AudioRenderer();

    bool init(const char* filePath);
    void start();
    void pause();
    void resume();
    void stop();

private:
    static void onInputAvailable(AMediaCodec *codec, void *userdata, int32_t index);
    static void onOutputAvailable(AMediaCodec *codec, void *userdata, int32_t index, AMediaCodecBufferInfo *info);
    static void onFormatChanged(AMediaCodec *codec, void *userdata, AMediaFormat *format);
    static void onError(AMediaCodec *codec, void *userdata, media_status_t err, int32_t actionCode, const char *detail);

    void feedInput(int32_t index);
    void drainOutput(int32_t index, AMediaCodecBufferInfo *info);

private:
    AMediaExtractor* extractor = nullptr;
    AMediaCodec* codec = nullptr;

    std::atomic<bool> running{false};
    std::atomic<bool> paused{false};
    std::mutex pauseMutex;
    std::condition_variable pauseCv;

    size_t totalPcmBytes = 0;
    std::chrono::steady_clock::time_point startTime;
};
```

```cpp
#include "AudioRenderer.h"
#include <android/log.h>
#include <cstring>

#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, "AudioRenderer", __VA_ARGS__)
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, "AudioRenderer", __VA_ARGS__)

AudioRenderer::AudioRenderer() {}
AudioRenderer::~AudioRenderer() {
    stop();
}

bool AudioRenderer::init(const char* filePath) {
    extractor = AMediaExtractor_new();
    if (AMediaExtractor_setDataSource(extractor, filePath) != AMEDIA_OK) {
        LOGE("Failed to set data source");
        return false;
    }

    int numTracks = AMediaExtractor_getTrackCount(extractor);
    int audioTrack = -1;
    for (int i = 0; i < numTracks; i++) {
        AMediaFormat* format = AMediaExtractor_getTrackFormat(extractor, i);
        const char* mime;
        if (AMediaFormat_getString(format, AMEDIAFORMAT_KEY_MIME, &mime) &&
            strncmp(mime, "audio/", 6) == 0) {
            audioTrack = i;
            AMediaFormat_delete(format);
            break;
        }
        AMediaFormat_delete(format);
    }

    if (audioTrack < 0) {
        LOGE("No audio track found");
        return false;
    }

    AMediaExtractor_selectTrack(extractor, audioTrack);
    AMediaFormat* format = AMediaExtractor_getTrackFormat(extractor, audioTrack);

    const char* mime;
    AMediaFormat_getString(format, AMEDIAFORMAT_KEY_MIME, &mime);

    codec = AMediaCodec_createDecoderByType(mime);
    if (!codec) {
        LOGE("Failed to create codec");
        AMediaFormat_delete(format);
        return false;
    }

    AMediaCodecOnAsyncNotifyCallback cbs {
        .onAsyncInputAvailable = AudioRenderer::onInputAvailable,
        .onAsyncOutputAvailable = AudioRenderer::onOutputAvailable,
        .onAsyncFormatChanged = AudioRenderer::onFormatChanged,
        .onAsyncError = AudioRenderer::onError
    };

    AMediaCodec_setCallback(codec, &cbs, this);
    if (AMediaCodec_configure(codec, format, nullptr, nullptr, 0) != AMEDIA_OK) {
        LOGE("Failed to configure codec");
        AMediaFormat_delete(format);
        return false;
    }
    AMediaFormat_delete(format);
    return true;
}

void AudioRenderer::start() {
    running = true;
    paused = false;
    totalPcmBytes = 0;
    startTime = std::chrono::steady_clock::now();
    AMediaCodec_start(codec);
}

void AudioRenderer::pause() {
    paused = true;
}

void AudioRenderer::resume() {
    paused = false;
    pauseCv.notify_all();
}

void AudioRenderer::stop() {
    running = false;
    resume(); // wake if paused

    if (codec) {
        AMediaCodec_stop(codec);
        AMediaCodec_delete(codec);
        codec = nullptr;
    }
    if (extractor) {
        AMediaExtractor_delete(extractor);
        extractor = nullptr;
    }
}

void AudioRenderer::onInputAvailable(AMediaCodec *codec, void *userdata, int32_t index) {
    auto* self = reinterpret_cast<AudioRenderer*>(userdata);
    self->feedInput(index);
}

void AudioRenderer::onOutputAvailable(AMediaCodec *codec, void *userdata, int32_t index, AMediaCodecBufferInfo *info) {
    auto* self = reinterpret_cast<AudioRenderer*>(userdata);
    self->drainOutput(index, info);
}

void AudioRenderer::onFormatChanged(AMediaCodec *codec, void *userdata, AMediaFormat *format) {
    LOGI("Output format changed");
}

void AudioRenderer::onError(AMediaCodec *codec, void *userdata, media_status_t err, int32_t actionCode, const char *detail) {
    LOGE("Codec error: %d (%s)", err, detail ? detail : "");
}

void AudioRenderer::feedInput(int32_t index) {
    if (!running) return;

    // Pause handling
    std::unique_lock<std::mutex> lock(pauseMutex);
    pauseCv.wait(lock, [this]() { return !paused.load() || !running.load(); });
    if (!running) return;
    lock.unlock();

    size_t bufSize;
    uint8_t* buf = AMediaCodec_getInputBuffer(codec, index, &bufSize);
    if (!buf) return;

    ssize_t sampleSize = AMediaExtractor_readSampleData(extractor, buf, bufSize);
    if (sampleSize < 0) {
        AMediaCodec_queueInputBuffer(codec, index, 0, 0, 0, AMEDIACODEC_BUFFER_FLAG_END_OF_STREAM);
    } else {
        int64_t pts = AMediaExtractor_getSampleTime(extractor);
        AMediaCodec_queueInputBuffer(codec, index, 0, sampleSize, pts, 0);
        AMediaExtractor_advance(extractor);
    }
}

void AudioRenderer::drainOutput(int32_t index, AMediaCodecBufferInfo *info) {
    if (info->size > 0) {
        totalPcmBytes += info->size;
    }

    AMediaCodec_releaseOutputBuffer(codec, index, false);

    if (info->flags & AMEDIACODEC_BUFFER_FLAG_END_OF_STREAM) {
        running = false;
        auto endTime = std::chrono::steady_clock::now();
        double elapsed = std::chrono::duration<double>(endTime - startTime).count();
        LOGI("Decode finished: %zu bytes PCM, time %.2f sec", totalPcmBytes, elapsed);
    }
}
```