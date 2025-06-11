```java
package com.example.opengleshistogram;

import android.opengl.GLES31;
import android.opengl.GLES11Ext;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;

public class ComputeHistogram {

    private static final int HISTOGRAM_SIZE = 16;
    private static final int HISTOGRAM_BYTES = HISTOGRAM_SIZE * 4;
    private int ssbo;
    private int computeProgram;

    public ComputeHistogram() {
        String computeShaderCode =
                "#version 310 es\n" +
                "#extension GL_OES_EGL_image_external_essl3 : require\n" +
                "precision mediump float;\n" +
                "layout(local_size_x = 16, local_size_y = 16) in;\n" +
                "layout(binding = 0) buffer Histogram {\n" +
                "    int hist[16];\n" +
                "};\n" +
                "uniform samplerExternalOES uInputTex;\n" +
                "void main() {\n" +
                "    ivec2 gid = ivec2(gl_GlobalInvocationID.xy);\n" +
                "    vec2 texSize = vec2(1280.0, 720.0); // hardcoded size\n" +
                "    vec2 uv = vec2(gid) / texSize;\n" +
                "    vec4 color = texture(uInputTex, uv);\n" +
                "    float luminance = dot(color.rgb, vec3(0.299, 0.587, 0.114));\n" +
                "    int bin = int(clamp(floor(luminance * 16.0), 0.0, 15.0));\n" +
                "    atomicAdd(hist[bin], 1);\n" +
                "}";

        initComputeShader(computeShaderCode);
        initSSBO();
    }

    private void initComputeShader(String shaderCode) {
        int shader = GLES31.glCreateShader(GLES31.GL_COMPUTE_SHADER);
        GLES31.glShaderSource(shader, shaderCode);
        GLES31.glCompileShader(shader);
        int[] compiled = new int[1];
        GLES31.glGetShaderiv(shader, GLES31.GL_COMPILE_STATUS, compiled, 0);
        if (compiled[0] == 0) {
            String log = GLES31.glGetShaderInfoLog(shader);
            throw new RuntimeException("Compute shader compile failed:\n" + log);
        }

        computeProgram = GLES31.glCreateProgram();
        GLES31.glAttachShader(computeProgram, shader);
        GLES31.glLinkProgram(computeProgram);
        GLES31.glDeleteShader(shader);
    }

    private void initSSBO() {
        int[] buf = new int[1];
        GLES31.glGenBuffers(1, buf, 0);
        ssbo = buf[0];
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssbo);
        GLES31.glBufferData(GLES31.GL_SHADER_STORAGE_BUFFER, HISTOGRAM_BYTES, null, GLES31.GL_DYNAMIC_COPY);
        GLES31.glBindBufferBase(GLES31.GL_SHADER_STORAGE_BUFFER, 0, ssbo);
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, 0);
    }

    public int[] compute(int textureOES, int width, int height) {
        // Clear histogram buffer
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssbo);
        ByteBuffer clear = ByteBuffer.allocateDirect(HISTOGRAM_BYTES).order(ByteOrder.nativeOrder());
        for (int i = 0; i < HISTOGRAM_SIZE; ++i) clear.putInt(0);
        clear.position(0);
        GLES31.glBufferSubData(GLES31.GL_SHADER_STORAGE_BUFFER, 0, HISTOGRAM_BYTES, clear);
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, 0);

        // Use compute program
        GLES31.glUseProgram(computeProgram);
        GLES31.glActiveTexture(GLES31.GL_TEXTURE0);
        GLES31.glBindTexture(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, textureOES);

        int texLoc = GLES31.glGetUniformLocation(computeProgram, "uInputTex");
        GLES31.glUniform1i(texLoc, 0);

        GLES31.glBindBufferBase(GLES31.GL_SHADER_STORAGE_BUFFER, 0, ssbo);

        // Dispatch compute
        int groupX = (width + 15) / 16;
        int groupY = (height + 15) / 16;
        GLES31.glDispatchCompute(groupX, groupY, 1);
        GLES31.glMemoryBarrier(GLES31.GL_SHADER_STORAGE_BARRIER_BIT);

        // Read back data from SSBO
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssbo);
        ByteBuffer mapped = (ByteBuffer) GLES31.glMapBufferRange(
                GLES31.GL_SHADER_STORAGE_BUFFER,
                0,
                HISTOGRAM_BYTES,
                GLES31.GL_MAP_READ_BIT
        );

        int[] result = new int[HISTOGRAM_SIZE];
        if (mapped != null) {
            mapped.order(ByteOrder.nativeOrder()).asIntBuffer().get(result);
            GLES31.glUnmapBuffer(GLES31.GL_SHADER_STORAGE_BUFFER);
        }
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, 0);
        return result;
    }
}
```