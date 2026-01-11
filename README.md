# HF-to-GGUF-INSTRUCTIONS


🦙 llama.cpp on Windows
HF → GGUF → Quantization → Testing (CPU-first, CUDA-optional)

This guide documents a reliable Windows workflow for:

Converting Hugging Face / LLaMA-Factory models to GGUF

Quantizing GGUF models

Testing models locally

Re-enabling CUDA later for GPU inference

⚠️ Important principle:

Conversion and quantization are CPU-only. CUDA is ONLY used for inference.

1️⃣ CUDA Requirement Clarification (READ THIS FIRST)
❌ CUDA is NOT required for:

Hugging Face → GGUF conversion

GGUF → quantized GGUF

CPU inference

Building llama-quantize.exe

✅ CUDA IS required for:

GPU-accelerated inference (-ngl flag)

llama-cli or llama-server GPU offload

Mental model (pipeline)
HF model (.safetensors)
        ↓  CPU + RAM only
convert_hf_to_gguf.py
        ↓  CPU + RAM only
Full-precision GGUF (F16)
        ↓  CPU + RAM only
llama-quantize.exe
        ↓
Quantized GGUF (Q4/Q5/etc.)
        ↓
llama-cli / llama-server
        ├─ CPU only (no CUDA)
        └─ GPU offload (CUDA ON)


This separation is why we build CPU-only first.

2️⃣ Prerequisites (Windows)
Required

Windows 10 / 11 (64-bit)

Python 3.10+

Git

Visual Studio 2022 Build Tools

Desktop development with C++

MSVC v143

Windows 10/11 SDK

CMake (official Kitware version recommended)
https://cmake.org/download/

Verify:

cmake --version
python --version

3️⃣ Clone llama.cpp
cd D:\antigravity\projects
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

4️⃣ Build llama.cpp tools (CPU-only, safest path)

This avoids CUDA + CMake toolchain issues and is all you need for conversion and quantization.

Clean build
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
mkdir build
cd build

Configure (CUDA OFF, CURL OFF)
cmake .. -DLLAMA_CUDA=OFF -DLLAMA_CURL=OFF

Build
cmake --build . --config Release

5️⃣ Verify tools
cd build\bin\Release
dir llama-*.exe


You should see:

llama-quantize.exe
llama-cli.exe


If yes → build is correct.

6️⃣ Convert Hugging Face → GGUF (NO CUDA)
Requirements for HF directory

Must contain:

config.json

model.safetensors.index.json

model-00001-of-*.safetensors

tokenizer files

Example:

D:\antigravity\projects\LLaMA-Factory\exports\ali_v1.2_merged

Run conversion (CPU only)

From llama.cpp root:

python convert_hf_to_gguf.py `
  "D:\antigravity\projects\LLaMA-Factory\exports\ali_v1.2_merged" `
  --outtype f16 `
  --outfile Ali_V1.2_Merged-F16.gguf


Verify:

dir *.gguf

7️⃣ Quantize GGUF (NO CUDA)

From:

D:\antigravity\projects\llama.cpp\build\bin\Release


Example (Q4_K_M recommended):

.\llama-quantize.exe `
  "D:\antigravity\projects\LLaMA-Factory\exports\ali_v1.2_merged\Ali_V1.2_Merged-F16.gguf" `
  ali_v1.2_Q4_K_M.gguf `
  Q4_K_M


⏳ CPU-heavy, RAM-heavy, no GPU used.

8️⃣ Test the model (CPU)
.\llama-cli.exe -m ali_v1.2_Q4_K_M.gguf -ngl 0


Persona / sanity test:

You are Ali Whitmore. Introduce yourself naturally, in character.


If it responds correctly, the model is valid.

9️⃣ Re-enable CUDA later (GPU inference)

Once everything works, you can rebuild with CUDA enabled.

Clean build again
cd D:\antigravity\projects\llama.cpp
Remove-Item -Recurse -Force build
mkdir build
cd build

Configure with CUDA (RTX 40-series example)
cmake .. -DLLAMA_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=89 -DLLAMA_CURL=OFF

Build
cmake --build . --config Release

🔥 Run with GPU offload
cd build\bin\Release

.\llama-cli.exe -m ali_v1.2_Q4_K_M.gguf -ngl 35


Adjust -ngl based on VRAM:

12 GB VRAM → ~30–40 layers (Q4_K_M)

🔑 Common mistakes to avoid

❌ Thinking CUDA is needed for conversion
❌ Fighting CUDA before quantization works
❌ Using Conda CMake with CUDA enabled
❌ Quantizing a file that doesn’t exist
❌ Mixing CMD ^ with PowerShell (use one line or backticks)

✅ Final checklist

 CPU tools built

 HF → GGUF conversion complete

 Quantization complete

 Model tested on CPU

 CUDA optionally re-enabled for inference

📌 Summary

CUDA is optional

CPU-first is the correct workflow

Quantization never uses GPU

Inference is the only CUDA-dependent step

This approach is stable, reproducible, and production-grade.
