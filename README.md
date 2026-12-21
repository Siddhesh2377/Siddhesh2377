# Siddhesh Sonar

![Profile views](https://komarev.com/ghpvc/?username=Siddhesh2377&label=Profile%20views&color=238636&style=flat)

Software engineer focused on LLM inference and the agent tooling around it. I have been putting side projects on GitHub since 2020.

Until November 2026 I was at [RunAnywhere](https://runanywhere.ai) (YC W26) for ten months, first as an intern and then as a software engineer. Agent launches used to spin up a new translation layer every time, so I replaced that with one gateway process that stays up between launches, and moved agent execution to **Rust** in wally. Some prompts do not need a large cloud model, so a local decision model (pplx-decider through **llama.cpp** and **MLX**) makes the routing choice on the device. Requests were also passing through six or seven internal services; collapsing that path and moving billing into a background job that writes to a **PostgreSQL** ledger brought a typical request from about 3 seconds to under a second.

On the device side I added the **Qualcomm Hexagon NPU** engine (qhexrt) to the Kotlin, Flutter, and React Native SDKs, speech routing that tries local transcription first, and **LoRA** support from the C++ core into the Android app. Fourteen SDK releases shipped across eight platforms in this period, along with the Android app itself, which I restructured around a separate inference process and rebuilt in Material 3.

Before that, at Ravian AI, I built the Android companion and the FastAPI/Postgres backend behind it for a desktop beta, with WebSocket sync across devices.

## Projects

[**ToolNeuron**](https://github.com/Siddhesh2377/ToolNeuron). Offline AI Android app in Kotlin and C++. Chat, vision, images, voice, and document search all stay on the device. 16K+ Play Store installs.

[**Ai-Systems-New**](https://github.com/Siddhesh2377/Ai-Systems-New). The C++ SDK behind ToolNeuron. llama.cpp for chat, QNN and MNN for images, ONNX Runtime for speech, exposed to Kotlin through JNI.

[**llama.cpp-android**](https://github.com/Siddhesh2377/llama.cpp-android). A llama.cpp fork tuned for phones. Generation is pinned to the big CPU cores and slows down gracefully when the device heats up; measured around 30 tok/s for a small LFM2-350M Q8_0 model on a single Cortex-X3 core.

[**ForgeAi**](https://github.com/Siddhesh2377/ForgeAi). Desktop workshop for local models in Rust and TypeScript. It can inspect GGUF and SafeTensors files, merge models twelve different ways, and prepare JSON, CSV, and Parquet datasets offline.

I also wrote Hexagon DSP kernels that skip the QNN SDK. The benchmark reported 8 TFLOPS. The matrix unit was fused off, and every output byte was zero. That writeup is [here](https://siddhesh-blogs.vercel.app/bypassing-qnn-running-llms-on-hexagon-dsp).

**C++** · **Rust** · **Kotlin** · **Python** · **TypeScript** · **llama.cpp** · **MLX** · **Qualcomm Hexagon NPU** · **PostgreSQL** · **Android**

[Blog](https://siddhesh-blogs.vercel.app) · [Email](mailto:siddheshsonar2377@gmail.com) · [LinkedIn](https://www.linkedin.com/in/siddhesh2377/)
