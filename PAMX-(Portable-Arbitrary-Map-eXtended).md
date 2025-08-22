<html><head></head><body>
<h1>📜 PAMX (Portable Arbitrary Map eXtended)</h1>
<p><strong>RFC Draft v0.1 – Developer Specification</strong></p>
<hr>
<h2>1. Overview</h2>
<p>PAMX is a tiled, intra-frame video codec designed for <strong>fast editing, HDR pipelines, and open licensing</strong>.<br>
Each frame is divided into independent tiles that may be raw or compressed (Zstd, LZ4, XZ).<br>
Audio is stored in <strong>PCM/WAV</strong> format. Metadata is embedded in JSON.</p>
<ul>
<li>
<p><strong>Self-contained frames</strong> → fast random access (like ProRes).</p>
</li>
<li>
<p><strong>Tiling</strong> → efficient GPU decode, viewport rendering.</p>
</li>
<li>
<p><strong>Flexible compression</strong> → choose between speed and size.</p>
</li>
<li>
<p><strong>HDR support</strong> → 8/10/12/16-bit int and 16f/32f float channels.</p>
</li>
</ul>
<hr>
<h2>2. File Layout</h2>
<pre><code>[File Header]
   ├─ Frame 0
   │    ├─ Frame Header
   │    ├─ Tile[0,0]
   │    ├─ Tile[0,1]
   │    └─ ...
   ├─ Frame 1
   │    └─ ...
   └─ [Audio Chunks]
   └─ [Optional Metadata Chunk]
</code></pre>
<hr>
<h2>3. File Header</h2>
<p><strong>Offset  Size  Field</strong></p>
<pre><code>0x00   4   Magic: "PAMX"
0x04   2   Version (e.g. 0x0001)
0x06   4   Width (pixels)
0x0A   4   Height (pixels)
0x0E   2   Bit Depth (8, 10, 12, 16, 16f, 32f)
0x10   1   Channels (3=RGB, 4=RGBA, etc.)
0x11   2   Tile Width (e.g. 64)
0x13   2   Tile Height (e.g. 64)
0x15   1   Default Compression (0=raw,1=zstd,2=lz4,3=xz)
0x16   2   Frame Rate (FPS ×1000, e.g. 23976 = 23.976fps)
0x18   1   Audio Present (0=no,1=yes)
0x19   13  Reserved (color primaries, transfer func)
</code></pre>
<p><strong>Total header size: 0x26 (38 bytes)</strong> → pad to 64 bytes for alignment.</p>
<h3>C Struct</h3>
<pre><code class="language-cpp">#pragma pack(push, 1)
struct PAMX_FileHeader {
    char magic[4];         // "PAMX"
    uint16_t version;      // 0x0001
    uint32_t width;
    uint32_t height;
    uint16_t bit_depth;    // 8,10,12,16,16f,32f
    uint8_t  channels;     // RGB=3, RGBA=4
    uint16_t tile_width;
    uint16_t tile_height;
    uint8_t  compression;  // 0=raw,1=zstd,2=lz4,3=xz
    uint16_t frame_rate;   // fps * 1000
    uint8_t  audio_present;
    uint8_t  reserved[13];
};
#pragma pack(pop)
</code></pre>
<hr>
<h2>4. Frame Header</h2>
<p><strong>Offset  Size  Field</strong></p>
<pre><code>0x00   4   Frame Index
0x04   8   Timestamp (nanoseconds PTS)
0x0C   4   Tile Count
0x10   2   Flags (bitfield: keyframe, metadata, etc.)
</code></pre>
<p><strong>Total: 18 bytes (pad to 32).</strong></p>
<h3>C Struct</h3>
<pre><code class="language-cpp">#pragma pack(push, 1)
struct PAMX_FrameHeader {
    uint32_t frame_index;
    uint64_t timestamp_ns;
    uint32_t tile_count;
    uint16_t flags;        // bit 0=keyframe, bit 1=has metadata
    uint8_t  reserved[10]; // pad to 32
};
#pragma pack(pop)
</code></pre>
<hr>
<h2>5. Tile Header</h2>
<p>Each tile is stored sequentially after the frame header.</p>
<p><strong>Offset  Size  Field</strong></p>
<pre><code>0x00   2   Tile X index
0x02   2   Tile Y index
0x04   2   Width  (edge tiles may be smaller)
0x06   2   Height
0x08   1   Compression (override global)
0x09   4   Data Size (compressed)
0x0D   4   Uncompressed Size
</code></pre>
<p><strong>Total: 17 bytes (pad to 24).</strong><br>
Followed by tile payload (<code>Data Size</code> bytes).</p>
<h3>C Struct</h3>
<pre><code class="language-cpp">#pragma pack(push, 1)
struct PAMX_TileHeader {
    uint16_t tile_x;
    uint16_t tile_y;
    uint16_t width;
    uint16_t height;
    uint8_t  compression;
    uint32_t data_size;
    uint32_t uncompressed_size;
    uint8_t  reserved[7];
};
#pragma pack(pop)
</code></pre>
<hr>
<h2>6. Audio Chunks</h2>
<ul>
<li>
<p>Stored either at the end of file or interleaved.</p>
</li>
<li>
<p>Format: <strong>WAV PCM</strong> (RIFF header + raw PCM).</p>
</li>
<li>
<p>Supports <code>int16</code>, <code>int24</code>, <code>int32</code>, <code>float32</code>.</p>
</li>
<li>
<p>Alignment: PCM chunks tagged with <code>frame_index</code> for sync.</p>
</li>
</ul>
<hr>
<h2>7. Metadata Chunk</h2>
<ul>
<li>
<p>JSON text, zstd-compressed.</p>
</li>
<li>
<p>Example (after decompress):</p>
</li>
</ul>
<pre><code class="language-json">{
  "codec": "PAMX",
  "version": 1,
  "color_space": "Rec2020",
  "transfer": "PQ",
  "chroma": "4:2:2",
  "editor": "Heliux SDK 0.1",
  "custom_tags": {
    "scene": "intro"
  }
}
</code></pre>
<hr>
<h2>8. Compression Codes</h2>

Code | Algorithm | Notes
-- | -- | --
0 | Raw | Fastest, no compression
1 | Zstd | Default: balance of speed/ratio
2 | LZ4 | Ultra-fast, lower ratio
3 | XZ | Archival mode, slowest


<hr>
<h2>9. Example Encoding Flow</h2>
<ol>
<li>
<p>Render frame → split into 64×64 tiles.</p>
</li>
<li>
<p>For each tile:</p>
<ul>
<li>
<p>Export raw RGBA/float buffer.</p>
</li>
<li>
<p>Compress (default = Zstd).</p>
</li>
<li>
<p>Write TileHeader + tile data.</p>
</li>
</ul>
</li>
<li>
<p>Write FrameHeader.</p>
</li>
<li>
<p>Repeat for each frame.</p>
</li>
<li>
<p>Append PCM audio chunks.</p>
</li>
<li>
<p>Append JSON metadata.</p>
</li>
</ol>
<hr>
<h2>10. Example Decoding Flow</h2>
<ol>
<li>
<p>Read FileHeader (determine bit depth, tiling, compression).</p>
</li>
<li>
<p>For each frame:</p>
<ul>
<li>
<p>Read FrameHeader.</p>
</li>
<li>
<p>Iterate tiles → decompress in parallel.</p>
</li>
<li>
<p>Assemble into framebuffer.</p>
</li>
</ul>
</li>
<li>
<p>Sync audio chunks with frame timestamps.</p>
</li>
<li>
<p>Load metadata JSON if present.</p>
</li>
</ol>
<hr>
<h1>📄 License &amp; Notices</h1>
<pre><code>Copyright 2025 Steven Starr

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at:

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
</code></pre>
<hr>
<h3>⚖️ Defensive Publication Notice</h3>
<p>The PAMX specification and reference implementation are published as prior art.<br>
This publication is intended to ensure that PAMX remains open, royalty-free, and unencumbered by software patents.<br>
Any attempt to assert patent rights over techniques described herein is invalid,<br>
as this work is explicitly released to the public domain of knowledge.</p>
<hr>
<h3>™ Trademark Notice</h3>
<p>“PAMX” and “Portable Arbitrary Map eXtended” are claimed as project trademarks.<br>
Use of the PAMX name in derivative works must not imply endorsement without express written permission.</p>
</body></html>