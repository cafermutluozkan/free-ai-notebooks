# 🚀 Free AI Notebooks — Image Upscaler (4K), Text-to-Video, AI Music Video, TTS & Music on Free GPU

> **The largest collection of free, ready-to-run AI notebooks.** Run state-of-the-art models — **MAGI-2 AI video with sound**, **AI Image Upscaling & Restoration (4K)**, Text-to-Image, Text-to-Video, Image-to-Video, 3D Gaussian Splat, Text-to-Motion, Voice Cloning, Text-to-Speech, AI Music Generation — on **Kaggle**, **Google Colab**, **Lightning AI**, **HuggingFace Spaces**, **Paperspace** & **Vast.ai**. Zero setup. One-click launch. Free T4 GPU.

**Quick links:** [All notebooks](#-notebooks) · [Quick start](#-quick-start) · [FAQ](#-faq)

[![YouTube](https://img.shields.io/badge/YouTube-SUBSCRIBE-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@thebuildai)
[![Instagram](https://img.shields.io/badge/Instagram-FOLLOW-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/thebuildai/)
[![TikTok](https://img.shields.io/badge/TikTok-FOLLOW-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@the.build.ai)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cafermutluozkan/)
[![Web](https://img.shields.io/badge/Web-VISIT-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.thebuildai.tech/)

---

## 🎯 What's Inside

| Category | Models | Modes |
|---|---|---|
| **🖼️ Image Upscaling & Restoration** | HYPIR (SD 2.1 + LoRA) | Single-pass 4K upscale, photo restoration, optional text prompt |
| **🎨 Text-to-Image & Editing** | Krea-2-Turbo, Fibo 2.0 | 8-step fast generation, style presets, JSON prompts, image editing |
| **🧊 3D** | TripoSplat | Single image → 3D Gaussian Splat |
| **🕺 Motion** | NVIDIA ARDY | Real-time text-to-motion |
| **🎬 Video Generation** | MAGI-2 (482B), LTX-Video, MiniMax H3 (+ pi-H3), Wan2.1, HunyuanVideo | Text-to-Video, Image-to-Video, First/Last Frame, Reference-to-Video, AI Story Mode, AI Music Video (lip-sync), Talking Video & AI Podcast (lip-sync) |
| **🗣️ Voice & Speech** | VoxCPM2, OmniVoice, MOSS-TTS, Qwen3-TTS | Voice Cloning, Text-to-Speech, Voice Design |
| **🎵 Music Generation** | ACE-Step, HeartMuLa | AI Music, LoRA Training |
| **📝 Transcription** | Cohere Transcribe | ASR, 14+ Languages |
| **🎭 Talking Head** | SoulX FlashHead | Audio-Driven Avatar |
| **⚡ Benchmarks (CPU, no GPU)** | Rust vs Python Speed Lab | Tokenizers, DataFrames, JSON, model files, pip vs uv, your own PyO3 Rust |

All notebooks include **Gradio web UI**, **progress bars**, **error handling** and **smart GPU memory management**.

---

## 📓 Notebooks

| Notebook | Description | Kaggle | Colab | Lightning AI | HuggingFace | Video |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| **🎬 MAGI-2: Free AI Video Generator with Sound** | Run **MAGI-2**, the **482-billion-parameter** video model by Sand AI, on free Kaggle **T4 x2** with the TheBuildAI T4 x2 Engine. Text-to-Video and Image-to-Video with voices, sound effects and music, and videos up to 20 s with several scenes. Made to run for free, not to be fast: **5 s take 52 min, 20 s take 136 min** (measured). Non-commercial model license. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/muratozkan26/magi-2-free-ai-video-with-sound-on-t4-x2) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/sand-ai/MAGI-2) | — |
| **⚡ One Minute MiniMax H3** | **14.4 s video with sound in 1 min 21 s** on Colab **L4** (uses compute units), or **~2.5-3 min** on free Kaggle **T4 x2** with Spark-Attn. Text/Image-to-Video, First + Last frame, 480p and 720p, and an AI Story Mode (up to ~58 s). | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/minimax-h3-spark-free-ai-video-generator) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/cafermutluozkan/free-ai-notebooks/blob/master/notebooks/one-minute-minimax-h3-ai-video-generator-google-colab.ipynb) | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | — |
| **🗣️ MiniMax H3 Lip Sync v2** | Photo + voice → **lip-synced talking video**, or two photos → an **AI podcast**. Cuts, up to 3 angles, Whisper transcript, voice cloning (30 languages). Free **T4 x2**. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/ultra-fast-minimax-h3-lip-sync-talking-videos) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/lK7GaIAC6OE) |
| **🎤 MiniMax H3 Music Video** | Song + singer photo → **lip-synced music video** with beat-synced cuts and an AI director. Up to 90 s, free **T4 x2**. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/ultra-fast-minimax-h3-music-video-free-ai-music) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/itk7YdyDNVI) |
| **⚡ Ultra Fast MiniMax H3** | **14.4 s video with sound in ~3 min** on free **T4 x2**. Text/Image-to-Video, First + Last frame and an AI Story Mode (up to ~46 s). | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/ultra-fast-minimax-h3-free-ai-video-with-sound) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=FpDKVxPuewg) |
| **Rust vs Python Speed Lab** | Real AI tools raced live on a free **CPU** (no GPU needed): pure-Python GPT-2 tokenizer vs Hugging Face tokenizers + tiktoken, pandas vs Polars, json vs orjson, PyTorch pickle vs safetensors, pip vs uv. Every race checks that both sides give the same answer and draws a 16:9 chart. Write your own Rust in the browser, compile it with PyO3 on Kaggle and race it against Python. Scoreboard + ZIP export. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/rust-vs-python-speed-lab-free-kaggle-cpu) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/cafermutluozkan/free-ai-notebooks/blob/master/notebooks/rust-vs-python-speed-lab-free-kaggle-no-gpu.ipynb) | — | — | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/TNeUJWFfDXo?si=JTB3o50-HKRJp859) |
| **Fibo 2.0 Image Studio** | BRIA Fibo 2.0 (8B, trained on licensed data) on ComfyUI with a Gradio studio: Text-to-Image with structured JSON (VGL) prompts, image editing with Fibo 2.0 Edit Turbo (4 steps, up to 3 references), and 4K upscaling with Real-ESRGAN + HYPIR. int8 weights fit a free T4; on Kaggle both T4 GPUs are used. Non-commercial model license (CC BY-NC 4.0). | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/fibo-2-0-free-ai-image-generator-editor) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://drive.google.com/file/d/1fWt1ky-wz9fOe6z51CIaZ5oz8c2OAeIW/view?usp=sharing) | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/briaai/Fibo-2.0-dev) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/_aBRuYyN1IY?si=UmuGB7t7SnfTkrtg) |
| **MiniMax H3 Reference to Video** | MiniMax H3 reference-to-video on ComfyUI with the H3 Reference Studio web UI, free Kaggle **T4 x2**. Build videos from your own references: up to 9 pictures, 3 videos (motion + soundtrack) and 3 audio clips, tagged in the prompt (<Picture 1>, <Video 1>, <Audio 1>). Up to 15 s with audio, VDN 8-step speed mode. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/minimax-h3-reference-to-video-free-t4-x2) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=2118ssI51PI) |
| **MiniMax H3 Fast Video Generator** | MiniMax H3 (int8, pruned) on ComfyUI with the H3 Studio web UI, running on free Kaggle **T4 x2**. Text-to-Video, Image-to-Video and First + Last frame, up to 15 s videos with generated audio. VDN 8-step speed mode, SHA256-verified downloads, password-protected public link. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/minimax-h3-fast-video-generator-free-t4-x2) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/MiniMaxAI/MiniMax-H3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/zgALArNSMR4?si=ksZE6sWIwyfZi5DD) |
| **HYPIR Image Upscaler (4K)** | HYPIR (SIGGRAPH Asia 2025) single-pass image restoration & upscaling up to 4K, fine-tuned SD 2.1 + LoRA with adversarial training (no iterative diffusion sampling). Auto-resizes oversized inputs, optional text prompts, interactive before/after comparison slider. Non-commercial model license. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/hypir-ai-image-upscaler-4k-t4-gpu) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1o8pdeds97e8M0ugHsPBDoq1NxlXTH1GU?usp=sharing) | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/lxq007/HYPIR) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/lAPKjjbR2r4?si=2CuhxULAOoXbRb3t) |
| **ARDY Motion Generator** | NVIDIA ARDY (SIGGRAPH 2026) real-time text-to-motion on free Kaggle Dual T4 GPUs. Autoregressive diffusion streams 3D human motion from text prompts, with a Llama-3-8B (LLM2Vec) text encoder on GPU 1, T4 FP16 compatibility patch, automatic CPU fallback, and an optional Cloudflare-tunneled interactive Viser demo. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/nvidia-ardy-text-to-motion-free-kaggle-dual-t4) | — | — | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/collections/nvidia/ardy) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/kY9E12yiR4Y?si=ActdzimEoD_0tnr_) |
| **Krea-2-Turbo** | Krea-2-Turbo 12B INT8 via Wan2GP + mmgp. Fast Text-to-Image in 8 steps with style presets, prompt enhancer and batch generation. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/krea-2-turbo-text-to-image-model-kaggle-edition) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://drive.google.com/file/d/1oLevYcr60hEwqXWSujkiaKicM120LhnA/view?usp=sharing) | [![Lightning](https://img.shields.io/badge/Lightning-792EE5?logo=lightning&logoColor=white)](https://lightning.ai/thebuildai-org/templates/krea-2-turbo-text-to-image-model) | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/krea/Krea-2-Turbo) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/8zw2J4343O4) |
| **LTX-Video Generator (T2V + I2V)** | LTX-2.3 22B Distilled via Wan2GP + mmgp. Text/Image-to-Video with progress bar, gallery & OOM protection. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/ltx-video-generator-kaggle-t4-gpu-edition) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://drive.google.com/file/d/1znYoCpBGv3O0wyW7w1Omwj5TGohzjks2/view?usp=sharing) | [![Lightning](https://img.shields.io/badge/Lightning-792EE5?logo=lightning&logoColor=white)](https://lightning.ai/thebuildai/templates/ltx-video-generator) | [![HF](https://img.shields.io/badge/Model-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Lightricks/LTX-2.3) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/-0SQEHFX7ZE?si=j818TnRli1aBIf7i) |
| **TripoSplat** | VAST-AI TripoSplat — single image to 3D Gaussian Splat. Interactive 3D viewer in Gradio. | [![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/cafermutluzkan/triposplat-kaggle-t4-gpu-edition) | [![Colab](https://img.shields.io/badge/Colab-F9AB00?logo=googlecolab&logoColor=white)](https://drive.google.com/file/d/1kUCLaLLL0XbJ7h3IfB1oixKQN7GL8eGe/view?usp=sharing) | [![Lightning](https://img.shields.io/badge/Lightning-792EE5?logo=lightning&logoColor=white)](https://lightning.ai/thebuildai/templates/triposplat) | [![HF](https://img.shields.io/badge/Demo-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/spaces/VAST-AI/TripoSplat) | [![YouTube](https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/C3SbmpUbz4M?si=w7O2cn-rQGWJoRfO) |

---

## ⚡ Quick Start

### Kaggle (Recommended for Video)
1. Click the **Kaggle** badge → "Copy & Edit"
2. **Settings → Accelerator → GPU T4 x1** (MAGI-2 needs **GPU T4 x2**)
3. **Settings → Internet → ON**
4. Click **Run All**
5. Wait for the **Gradio public URL** in the output

### Google Colab
1. Click the **Colab** badge
2. **Runtime → Change runtime type → T4 GPU** (One Minute MiniMax H3 needs the **L4 GPU**)
3. **Runtime → Run All**
4. Wait for the **Gradio public URL**

### Lightning AI
1. Click the **Lightning** badge
2. Open in GPU Studio (T4 or L4)
3. Run cells in order
4. Wait for the **Gradio public URL**

### HuggingFace Spaces
1. Click the **Spaces** badge
2. No GPU setup needed — runs on HF infrastructure
3. Use the web UI directly

---

## 💡 Pro Tips

- **First run downloads models** (~5-20 GB, MAGI-2 about 133 GB). Subsequent runs use cache.
- **VRAM running out?** Lower resolution (512×512) or reduce frames (25).
- **Want faster generation?** Reduce inference steps (15-20).
- **Need longer videos?** Use frame interpolation tools after generation.
- **Colab "Torch not compiled with CUDA enabled"?** No GPU is attached — *Runtime → Change runtime type → T4 GPU*, then restart the session.

---

## 🔧 Requirements

| Platform | GPU | RAM | Notes |
|---|---|---|---|
| Kaggle | T4 / P100 | 30 GB | Best for video models |
| Google Colab | T4 | 12 GB | Good for TTS & music |
| Lightning AI | T4 / L4 | 15-30 GB | GPU Studio, free tier |
| HF Spaces | Free tier | — | Instant, no setup |

---

## ❓ FAQ

**How can I run MAGI-2 for free?**
Open the [MAGI-2 Kaggle notebook](https://www.kaggle.com/code/muratozkan26/magi-2-free-ai-video-with-sound-on-t4-x2), click *Copy & Edit*, choose **GPU T4 x2**, turn **Internet** on and click *Run All*. About 25 minutes later you get a private link to a web page where you write your prompt. No graphics card of your own and no paid API.

**How long does MAGI-2 take on Kaggle's free T4 x2?**
Measured in December 2026 at 896x512 with sound and 8 steps: 52 minutes for a 5-second video and 136 minutes for a 20-second video with four scenes.

**Is there a free AI image upscaler that runs on Kaggle or Colab?**
Yes — the HYPIR notebooks above upscale and restore images up to 4K on a free T4 GPU with a Gradio web UI.

**Why does my 8000×6000 image get resized?**
Output is capped at 4096×4096 so a single T4 doesn't run out of memory. The notebook now downscales the input automatically to fit; use a lower upscale factor (1×–2×) for very large photos.

**Can I use the results commercially?**
HYPIR's code and weights are non-commercial only. MAGI-2 and the videos made with it are non-commercial only too, and its license counts income from ads as commercial. Check each model's license before commercial use.

**Do I need to install anything?**
No. Everything runs in the browser on Kaggle, Colab or Lightning AI — just enable a GPU.

---

## 📺 Video Tutorials

Each notebook has a dedicated YouTube tutorial on [@thebuildai](https://www.youtube.com/@thebuildai). Subscribe for step-by-step walkthroughs.

---

## ⭐ Star History

If you find this useful, please ⭐ the repo. It helps more people discover free AI tools.

---

## 🤝 Contributing

1. Fork the repo
2. Add your notebook to `notebooks/`
3. Update the table in README.md
4. Submit a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📜 License

Notebook code is open-source under [MIT License](LICENSE). Models downloaded by the notebooks keep their own licenses (e.g. HYPIR and MAGI-2 are non-commercial only).

**Exception:** the MAGI-2 notebook is not under the MIT License. The TheBuildAI T4 x2 Engine and TheBuildAI Studio in it are © 2026 TheBuildAI, free to run in the notebook for personal, non-commercial use. To use them anywhere else, write to info@thebuildai.tech. The open-source projects it builds on keep their own licenses, listed at the end of the notebook.

---

<p align='center'>
  <a href='https://www.youtube.com/@thebuildai'><img src='https://img.shields.io/badge/YouTube-SUBSCRIBE-red?logo=youtube&logoColor=white' height='24'></a>
  <a href='https://www.instagram.com/thebuildai/'><img src='https://img.shields.io/badge/Instagram-FOLLOW-E4405F?logo=instagram&logoColor=white' height='24'></a>
  <a href='https://www.tiktok.com/@the.build.ai'><img src='https://img.shields.io/badge/TikTok-FOLLOW-000000?logo=tiktok&logoColor=white' height='24'></a>
  <a href='https://github.com/cafermutluozkan'><img src='https://img.shields.io/badge/GitHub-FOLLOW-181717?logo=github&logoColor=white' height='24'></a>
  <a href='https://www.linkedin.com/in/cafermutluozkan/'><img src='https://img.shields.io/badge/LinkedIn-CONNECT-0A66C2?logo=linkedin&logoColor=white' height='24'></a>
  <br><br>
  <b>Free AI Notebooks — Built by <a href='https://www.thebuildai.tech/'>TheBuildAI</a> 🌍</b>
</p>
