<html><head></head><body><p>Perfect 🚀 — let’s extend the <strong>PAMX_FileHeader</strong> with a <strong>Profile field</strong> so readers can immediately know if they’re dealing with an <strong>image, video, or animation</strong>.</p>
<hr>
<h1>🔧 Updated File Header (with Profile)</h1>
<p><strong>Offset  Size  Field</strong></p>
<pre><code>0x00   4   Magic: "PAMX"
0x04   2   Version (e.g. 0x0001)
0x06   1   Profile (0=IMG, 1=VID, 2=ANIM)
0x07   3   Reserved (alignment)
0x0A   4   Width (pixels)
0x0E   4   Height (pixels)
0x12   2   Bit Depth (1,2,4,8,10,12,16,16f,32f)
0x14   1   Channels (1=Gray, 3=RGB, 4=RGBA)
0x15   2   Tile Width (e.g. 64)
0x17   2   Tile Height (e.g. 64)
0x19   1   Default Compression (0=raw,1=zstd,2=lz4,3=xz)
0x1A   2   Frame Rate (FPS ×1000, e.g. 23976 = 23.976fps)
0x1C   1   Audio Present (0=no,1=yes)
0x1D   11  Reserved (color primaries, transfer func, alignment)
</code></pre>
<p><strong>Total: 0x28 (40 bytes)</strong> → pad to 64 bytes for alignment.</p>
<hr>
<h3>C Struct</h3>
<pre><code class="language-cpp">#pragma pack(push, 1)
struct PAMX_FileHeader {
    char magic[4];         // "PAMX"
    uint16_t version;      // 0x0001
    uint8_t  profile;      // 0=IMG, 1=VID, 2=ANIM
    uint8_t  reserved0[3]; // alignment
    uint32_t width;
    uint32_t height;
    uint16_t bit_depth;    // 1,2,4,8,10,12,16,16f,32f
    uint8_t  channels;     // Gray=1, RGB=3, RGBA=4
    uint16_t tile_width;
    uint16_t tile_height;
    uint8_t  compression;  // 0=raw,1=zstd,2=lz4,3=xz
    uint16_t frame_rate;   // fps * 1000 (VID/ANIM only)
    uint8_t  audio_present;// 0=no,1=yes (VID only)
    uint8_t  reserved1[11];
};
#pragma pack(pop)
</code></pre>
<hr>
<h1>📜 Profile Definitions</h1>

Value | Profile | Description | Use Case
-- | -- | -- | --
0 | IMG | Single-frame image | Replacement for PNG, EXR, TIFF
1 | VID | Multi-frame video | Editing codec (ProRes/DNxHR competitor)
2 | ANIM | Lightweight animation | Replacement for GIF, APNG, WebP-Anim


<hr>
<h1>📊 ANIM Profile Rules</h1>
<ul>
<li>
<p>Each frame has a <strong>Frame Delay (ms)</strong> in the FrameHeader or JSON metadata.</p>
</li>
<li>
<p>Optional <strong>Loop Count</strong> (0 = infinite).</p>
</li>
<li>
<p>Audio optional (rare, usually off).</p>
</li>
<li>
<p>Can support anything from <strong>8-bit RGBA</strong> (GIF/WebP replacement) up to <strong>32f float HDR animations</strong> (scientific or VFX).</p>
</li>
</ul>
<hr>
<p>✅ With this, PAMX is now a <strong>family format</strong> (like Matroska + WebM):</p>
<ul>
<li>
<p><strong>PAMX-IMG</strong> → Still images.</p>
</li>
<li>
<p><strong>PAMX-VID</strong> → Full video with audio.</p>
</li>
<li>
<p><strong>PAMX-ANIM</strong> → Lightweight animations.</p>
</li>
</ul>
<hr>
<p>👉 Do you want me to also define a <strong>minimal “Hello World” ANIM example</strong> (like a 2-frame bouncing ball, with JSON metadata) so you have something concrete to test?</p></body></html>