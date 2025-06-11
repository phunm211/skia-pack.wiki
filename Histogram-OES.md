```cpp
#ifndef HISTOGRAM_COMPUTER_H
#define HISTOGRAM_COMPUTER_H

#include <GLES3/gl31.h>
#include <EGL/egl.h>
#include <vector>
#include <string>
#include <cstring>
#include <cstdio>

class HistogramComputer {
public:
    GLuint program = 0;
    GLuint ssbo = 0;
    std::vector<GLuint> histogram;

    HistogramComputer() {
        histogram.resize(256, 0);
        createShaderProgram();
        createSSBO();
    }

    ~HistogramComputer() {
        glDeleteBuffers(1, &ssbo);
        glDeleteProgram(program);
    }

    void compute(GLuint oesTexture, int width, int height) {
        glUseProgram(program);

        glActiveTexture(GL_TEXTURE0);
        glBindTexture(GL_TEXTURE_EXTERNAL_OES, oesTexture);
        glUniform1i(glGetUniformLocation(program, "uTexture"), 0);

        // Clear SSBO to zero
        std::vector<GLuint> zero(256, 0);
        glBindBuffer(GL_SHADER_STORAGE_BUFFER, ssbo);
        glBufferSubData(GL_SHADER_STORAGE_BUFFER, 0, sizeof(GLuint) * 256, zero.data());
        glBindBufferBase(GL_SHADER_STORAGE_BUFFER, 1, ssbo);

        // Dispatch compute
        glDispatchCompute((GLuint)(width + 15) / 16, (GLuint)(height + 15) / 16, 1);
        glMemoryBarrier(GL_SHADER_STORAGE_BARRIER_BIT);

        // Read back
        glBindBuffer(GL_SHADER_STORAGE_BUFFER, ssbo);
        void* ptr = glMapBufferRange(GL_SHADER_STORAGE_BUFFER, 0, sizeof(GLuint) * 256, GL_MAP_READ_BIT);
        if (ptr) {
            std::memcpy(histogram.data(), ptr, sizeof(GLuint) * 256);
            glUnmapBuffer(GL_SHADER_STORAGE_BUFFER);
        }
    }

    const std::vector<GLuint>& getHistogram() const {
        return histogram;
    }

private:
    void createShaderProgram() {
        const char* computeSrc = R"(
            #version 310 es
            #extension GL_OES_EGL_image_external_essl3 : require

            layout(local_size_x = 16, local_size_y = 16) in;
            layout(binding = 0) uniform samplerExternalOES uTexture;

            layout(std430, binding = 1) buffer Histogram {
                uint bins[256];
            };

            void main() {
                ivec2 coord = ivec2(gl_GlobalInvocationID.xy);
                vec3 color = texture(uTexture, vec2(coord) / vec2(imageSize(uTexture))).rgb;
                float luminance = dot(color, vec3(0.299, 0.587, 0.114));
                uint index = uint(clamp(luminance * 255.0, 0.0, 255.0));
                atomicAdd(bins[index], 1);
            }
        )";

        GLuint shader = glCreateShader(GL_COMPUTE_SHADER);
        glShaderSource(shader, 1, &computeSrc, nullptr);
        glCompileShader(shader);

        GLint success;
        glGetShaderiv(shader, GL_COMPILE_STATUS, &success);
        if (!success) {
            char info[512];
            glGetShaderInfoLog(shader, 512, nullptr, info);
            fprintf(stderr, "Compute Shader Compile Error: %s\n", info);
        }

        program = glCreateProgram();
        glAttachShader(program, shader);
        glLinkProgram(program);

        glDeleteShader(shader);
    }

    void createSSBO() {
        glGenBuffers(1, &ssbo);
        glBindBuffer(GL_SHADER_STORAGE_BUFFER, ssbo);
        glBufferData(GL_SHADER_STORAGE_BUFFER, sizeof(GLuint) * 256, nullptr, GL_DYNAMIC_COPY);
    }
};

#endif // HISTOGRAM_COMPUTER_H
```