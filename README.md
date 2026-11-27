# LYING

Game simulasi interogasi detektif 2D untuk Windows PC yang memadukan deteksi mikro-ekspresi wajah *real-time* melalui webcam (Unity Inference Engine / ONNX) dengan model bahasa lokal (Ollama — Llama 3).

## Fitur Utama

- **Deteksi Mikro-Ekspresi Real-Time (ONNX / Sentis 2.6):** Mengenali ekspresi *Marah*, *Bahagia*, *Netral*, dan *Terkejut* secara langsung melalui webcam tanpa mengirim data kamera ke server eksternal.
- **Dialog Dinamis LLM Lokal (Ollama — Llama 3):** Tersangka merespons argumen ketikan bebas pemain secara kontekstual dan mengingat riwayat percakapan.
- **Hybrid Offline Fallback:** Permainan tetap dapat dimainkan hingga selesai menggunakan dialog cadangan kontekstual apabila Ollama tidak dijalankan.

## Unduh

[Releases v1.0](https://github.com/SamsulBasikal/Lying/releases/tag/v1.0) (`Lying.zip`).

## Kebutuhan Sistem

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Perangkat Keras:** Webcam (internal laptop atau eksternal USB), keyboard, dan mouse
- **[Ollama]** (https://ollama.com/download) dengan model `llama3` (~4,7 GB) untuk mengaktifkan dialog AI generatif penuh

## Cara Menjalankan

1. Unduh `Lying.zip` dari halaman [Releases](https://github.com/SamsulBasikal/Lying/releases) dan ekstrak ke dalam satu folder.
2. Instal **Ollama**, pastikan berjalan di latar belakang, lalu unduh dan muat model ke memori melalui Command Prompt / Terminal:
   ```bash
   ollama pull llama3
   ollama run llama3
