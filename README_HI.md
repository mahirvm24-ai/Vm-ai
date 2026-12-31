# VM AI Android Starter (v0.1.0)

Yeh **Android project ka starter scaffold** hai, final AI app/APK nahi. Isme VM AI ka basic Android interface hai. Chat abhi placeholder response dikhata hai—yeh jaan-boojhkar hai; bina local model runtime ke asli offline AI response ka daawa nahi kiya gaya.

## Aapke phone ke liye target
- OnePlus Nord CE 2 Lite 5G
- Snapdragon 695, 6 GB RAM, 128 GB storage
- Target ABI: `arm64-v8a`
- Shuruaat: chhota quantized GGUF model (lagbhag 1B–3B class), context 2K–4K; speed/heat/RAM ko device par test karna hoga.

## Mobile se APK build
1. ZIP ko download karke extract karein.
2. GitHub par naya repository banakar is project ke files upload karein.
3. GitHub Codespaces mein repository open karein.
4. Android SDK/Gradle build environment configure karein; phir `./gradlew assembleDebug` chalayein.
5. APK path: `app/build/outputs/apk/debug/app-debug.apk`

Note: Codespaces container mein Android SDK/Java/Gradle setup zaroori hoga. Sirf source ZIP apne aap APK nahi banata.

## Asli offline AI engine ka agla engineering step
Official `llama.cpp` Android example ko integrate karna hoga:
https://github.com/ggml-org/llama.cpp/tree/master/examples/llama.android

Official Android guide:
https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md

Engine integration mein:
- GGUF model ko user-selected file se app-private storage mein copy karna
- Model load/unload lifecycle
- Token streaming ko chat UI se jodna
- Background thread, cancellation, memory limits
- Device par benchmark aur crash/thermal tests

## Feature status
- VM AI Android UI: starter included
- Local LLM inference: not yet integrated
- Offline voice / translation / image generation: not yet integrated
- APK: not built

Is starter ko production app kehne se pehle local model integration, testing, permissions, signing aur privacy checks complete karne honge.
