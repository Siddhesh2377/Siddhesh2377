# Siddhesh Sonar

![Profile views](https://komarev.com/ghpvc/?username=Siddhesh2377&label=Profile%20views&color=238636&style=flat)

Android developer. I build production Android apps and mobile SDKs, and I run AI models on phones.

Until November 2026 I was at [RunAnywhere](https://runanywhere.ai) (YC W26). My work there was the Kotlin side of the SDK and their Android app on the Play Store. I redesigned the app with Material 3 Expressive and moved inference into a background service over AIDL. I also worked with the Qualcomm team to run LLM, VLM, speech-to-text and text-to-speech models on the Hexagon NPU.

Before that I built the beta version of Ravian AI for more than 150 desktop beta users. I worked on the Android side (Kotlin, MVVM) and the backend, and I made cross-device communication work over WebSockets.

## Projects

[**ToolNeuron**](https://github.com/Siddhesh2377/ToolNeuron). Offline Android AI app in Kotlin and Jetpack Compose. Chat, images, and speech stay on the device. 16K+ installs on the Play Store.

[**Ai-Systems-New**](https://github.com/Siddhesh2377/Ai-Systems-New). The C++ SDK behind ToolNeuron. llama.cpp for chat, QNN and MNN for images, ONNX Runtime for speech.

[**llama.cpp-android**](https://github.com/Siddhesh2377/llama.cpp-android). llama.cpp for Android, with ARM kernels and big.LITTLE scheduling. About 50 tokens/s on one Cortex-X3 core.

[**ForgeAI**](https://github.com/Siddhesh2377/ForgeAi). Desktop app to load, inspect, and merge model files. Rust and Tauri.

I also wrote Hexagon DSP kernels that skip the QNN SDK. The benchmark reported 8 TFLOPS. The matrix unit was fused off. [Writeup](https://siddhesh-blogs.vercel.app/bypassing-qnn-running-llms-on-hexagon-dsp).

`Kotlin` `Android` `Jetpack Compose` `MVVM` `Material 3` `Room` `Retrofit` `WorkManager` `C++` `llama.cpp` `GGML` `Hexagon` `MLX`

[Blog](https://siddhesh-blogs.vercel.app) · [Email](mailto:siddheshsonar2377@gmail.com) · [LinkedIn](https://www.linkedin.com/in/siddhesh2377/)
