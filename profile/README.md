<div align="center">
    <h1>
    🍑 TaoLiveAIGC Team <img src="./assets/fig/Hi.gif" width="40px">
    </h1>
    <p>
    Taobao & Tmall Group<br>
    </p>
</div>

We are the **TaoLiveAIGC** Team at [Taobao & Tmall, Alibaba Group](https://www.alibaba.com/), building **next-generation digital humans for live commerce**. Our work spans speech, LLMs, video generation, and multimodal intelligence, enabling natural and real-time interaction at scale.

- Github: https://github.com/TaoLiveAIGC
- Huggingface: https://huggingface.co/TaoLiveAIGC

## 💻 Research Projects

### 🎥 Video Generation

- 🚀**TaoMate-RefVSR**: Reference-Based Two-Step Video Super-Resolution (480p → 2K with text & texture recovery)  
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/TaoMate-RefVSR/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/TaoMate-RefVSR) [![Online Demo](https://img.shields.io/badge/%F0%9F%A4%97%20Online%20Demo-HF%20Space-2ea043)](https://huggingface.co/spaces/hugging-apps/taomate-refvsr) [![ComfyUI](https://img.shields.io/badge/ComfyUI-Single_GPU-187968)](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/tree/comfyui#comfyui) [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TaoMate-RefVSR?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/)
   - 🤩2026/12/15: [**Run TaoMate-RefVSR in ComfyUI**](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/tree/comfyui#comfyui) on a single NVIDIA GPU with the existing weights. [Download the example workflow](https://raw.githubusercontent.com/TaoLiveAIGC/TaoMate-RefVSR/comfyui/workflows/taomate_refvsr.json).
   - 🤩2026/12/15: Added [**4-way baseline comparisons**](https://taoliveaigc.github.io/TaoMate-RefVSR/#comparisons) against NVlabs Open-H3 IC and MiniMax H3 Official 2K, plus a live single-GPU [**Hugging Face Space demo**](https://huggingface.co/spaces/hugging-apps/taomate-refvsr).
   - 🤩2026/12/10: Released full-clip inference code and [**TaoMate-RefVSR weights**](https://huggingface.co/TaoLiveAIGC/TaoMate-RefVSR) (generator adapter + paired latent upsampler) on Hugging Face for two-step 2K video super-resolution.
   - 🤩2026/12/04: Our [interactive demos](https://taoliveaigc.github.io/TaoMate-RefVSR/#collection) show two-step restoration to 2K for product lettering, fine details, and long videos.

- 🚀**TaoMate-HD**: Progressive-Resolution Autoregressive Audio-Video Generation  
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2611.03394) 
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/TaoMate-HD/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/TaoMate-HD)  [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TaoMate-HD?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TaoMate-HD)
  
- 🚀**TaoMate-FVSR**: Audio-Guided Facial Video Restoration  
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2611.03393) 
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/TaoMate-FVSR/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/TaoMate-FVSR)  [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TaoMate-FVSR?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TaoMate-FVSR/)

- 🚀**TaoMate-H3**: TaoMate training with MiniMax H3. Streaming video generation with 3-step LoRA.   
   [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/collections/TaoLiveAIGC/taomate-h3)  [![ModelScope](https://img.shields.io/badge/ModelScope-Model-white?labelColor=%23EF3D5D)](https://modelscope.ai/models/TaoLiveAIGC/TaoMate-H3)  [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TaoMate-H3?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TaoMate-H3)
   - 🤩2026/12/01: We’ve released the latest **TaoMate-F1** [weights](https://huggingface.co/TaoLiveAIGC/TaoMate-H3-FL2VA) for streaming audio-visual generation from first and last frames. Our [paper](https://arxiv.org/abs/2611.38003) and [demo](https://gatswei.github.io/Taomate-F1-Demo/) are now available.
   - 🤩2026/11/10: We introduce the first streaming [Ref2AV](https://huggingface.co/TaoLiveAIGC/TaoMate-R1) model, **TaoMate-R1**. Image and video references guide three-step generation of video and sound together. [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2611.14307) 
   - 🤩2026/11/03: We released the inference code for [**TaoMate-FVSR**](https://github.com/TaoLiveAIGC/TaoMate-FVSR), which uses audio and visual references to restore faces in video. See the [paper](https://arxiv.org/abs/2611.03393) and [before-and-after demos](https://taoliveaigc.github.io/TaoMate-FVSR/).
   - 🤩2026/10/15: We release the first streaming [FL2AV](https://huggingface.co/TaoLiveAIGC/TaoMate-H3-FL2VA) model. Have fun! ❤️
   - 🤩2026/09/08: We first migrate MiniMax H3 to TaoMate (T2AV) for streaming, with the complete streaming FL2AV and Ref2AV on the way, please stay tuned.

- **TaoMate**: Anchor-Guided Memory Bridging Evolving and Reference States for Real-Time Audio-Video Digital Human Generation   
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2607.24359) 
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/TaoMate/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/TaoMate) [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TaoMate?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TaoMate)
  
- **TBDub**: Production-Oriented Visual Dubbing   
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2609.06144) [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/TBDub/) [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TBDub?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TBDub) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/TBDub) [![License](https://img.shields.io/badge/License-Apache--2.0-yellow)](https://www.apache.org/licenses/LICENSE-2.0)

- 🚀**AptAvatar**: Fast and Vivid Long-Form Audio-Driven Video Generation for Production-Ready Avatars   
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2607.24013) 
  [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/AptAvatar) [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/AptAvatar?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/AptAvatar)

- **CoInteract**: Spatially-Structured Co-Generation for Interactive Human-Object Video Synthesis   
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2604.19636) 
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://xinxiaozhe12345.github.io/CoInteract_Project/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/georgexin/cointeract) [![GitHub Stars](https://img.shields.io/github/stars/luoxyhappy/CoInteract?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/CoInteract)

### 🎙️ TTS

- **Qwen3-TTS-TBLive**: Live-Streaming Domain-adaption Built on Qwen3-TTS-1.7B Base model   
  [![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://taoliveaigc.github.io/Qwen3-TTS-TBLive-Infer/) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-yellow)](https://huggingface.co/TaoLiveAIGC/Qwen3-TTS-TBLive-Base)

### 🌐 Multimodal Large Language Model

- 🚀**TLive-Omni**: An Omni-Modal Understanding Model for E-Commerce Live Streaming  
  [![arXiv](https://img.shields.io/badge/arXiv-Paper-red.svg)](https://arxiv.org/abs/2608.20958)
  [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-4B-yellow)](https://huggingface.co/TaoLiveAIGC/TLive-Omni-4B) [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-9B-yellow)](https://huggingface.co/TaoLiveAIGC/TLive-Omni-9B) [![GitHub Stars](https://img.shields.io/github/stars/TaoLiveAIGC/TLive-Omni?style=social&label=GitHub+Stars)](https://github.com/TaoLiveAIGC/TLive-Omni)
