```java
package your.package.name;

import android.opengl.GLES11Ext;
import android.opengl.GLES31;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.IntBuffer;

public class OesHistogramComputer {
    private final int computeProgram;
    private final int ssbo;
    private final int width, height;
    private final int textureOES;

    public OesHistogramComputer(int textureOES, int width, int height) {
        this.textureOES = textureOES;
        this.width = width;
        this.height = height;
        computeProgram = createComputeProgram();
        ssbo = createSSBO();
    }

    private int createComputeProgram() {
        final String computeShaderSrc = "#version 310 es\n" +
                "#extension GL_OES_EGL_image_external_essl3 : require\n" +
                "layout(local_size_x = 16, local_size_y = 16) in;\n" +
                "layout(binding = 0) uniform samplerExternalOES uInputTexture;\n" +
                "layout(std430, binding = 1) buffer HistogramBuffer {\n" +
                "    uint histogram[16];\n" +
                "};\n" +
                "uniform ivec2 uTextureSize;\n" +
                "void main() {\n" +
                "    ivec2 coord = ivec2(gl_GlobalInvocationID.xy);\n" +
                "    if (coord.x >= uTextureSize.x || coord.y >= uTextureSize.y) return;\n" +
                "    vec2 uv = vec2(coord) / vec2(uTextureSize);\n" +
                "    vec4 color = texture(uInputTexture, uv);\n" +
                "    float gray = dot(color.rgb, vec3(0.299, 0.587, 0.114));\n" +
                "    int bin = int(gray * 15.999); // 16 bins\n" +
                "    atomicAdd(histogram[bin], 1u);\n" +
                "}\n";

        int shader = GLES31.glCreateShader(GLES31.GL_COMPUTE_SHADER);
        GLES31.glShaderSource(shader, computeShaderSrc);
        GLES31.glCompileShader(shader);

        int[] compileStatus = new int[1];
        GLES31.glGetShaderiv(shader, GLES31.GL_COMPILE_STATUS, compileStatus, 0);
        if (compileStatus[0] == 0) {
            String log = GLES31.glGetShaderInfoLog(shader);
            GLES31.glDeleteShader(shader);
            throw new RuntimeException("Compute shader compile failed: " + log);
        }

        int program = GLES31.glCreateProgram();
        GLES31.glAttachShader(program, shader);
        GLES31.glLinkProgram(program);
        GLES31.glDeleteShader(shader);

        int[] linkStatus = new int[1];
        GLES31.glGetProgramiv(program, GLES31.GL_LINK_STATUS, linkStatus, 0);
        if (linkStatus[0] == 0) {
            String log = GLES31.glGetProgramInfoLog(program);
            GLES31.glDeleteProgram(program);
            throw new RuntimeException("Compute program link failed: " + log);
        }

        return program;
    }

    private int createSSBO() {
        int[] buffers = new int[1];
        GLES31.glGenBuffers(1, buffers, 0);
        int ssboId = buffers[0];

        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssboId);
        GLES31.glBufferData(GLES31.GL_SHADER_STORAGE_BUFFER, 16 * 4, null, GLES31.GL_DYNAMIC_COPY);
        GLES31.glBindBufferBase(GLES31.GL_SHADER_STORAGE_BUFFER, 1, ssboId);
        return ssboId;
    }

    public int[] computeHistogram() {
        // Clear histogram buffer
        ByteBuffer zeroBuffer = ByteBuffer.allocateDirect(16 * 4).order(ByteOrder.nativeOrder());
        for (int i = 0; i < 16; i++) zeroBuffer.putInt(0);
        zeroBuffer.rewind();

        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssbo);
        GLES31.glBufferSubData(GLES31.GL_SHADER_STORAGE_BUFFER, 0, 16 * 4, zeroBuffer);

        GLES31.glUseProgram(computeProgram);

        int texLoc = GLES31.glGetUniformLocation(computeProgram, "uInputTexture");
        int sizeLoc = GLES31.glGetUniformLocation(computeProgram, "uTextureSize");

        GLES31.glUniform1i(texLoc, 0);
        GLES31.glUniform2i(sizeLoc, width, height);

        GLES31.glActiveTexture(GLES31.GL_TEXTURE0);
        GLES31.glBindTexture(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, textureOES);

        GLES31.glDispatchCompute((width + 15) / 16, (height + 15) / 16, 1);
        GLES31.glMemoryBarrier(GLES31.GL_SHADER_STORAGE_BARRIER_BIT);

        // Read result
        ByteBuffer readBuffer = ByteBuffer.allocateDirect(16 * 4).order(ByteOrder.nativeOrder());
        GLES31.glBindBuffer(GLES31.GL_SHADER_STORAGE_BUFFER, ssbo);
        GLES31.glGetBufferSubData(GLES31.GL_SHADER_STORAGE_BUFFER, 0, 16 * 4, readBuffer);

        int[] histogram = new int[16];
        IntBuffer intBuf = readBuffer.asIntBuffer();
        intBuf.get(histogram);
        return histogram;
    }
}
```