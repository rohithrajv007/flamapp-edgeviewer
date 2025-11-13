# EdgeViewer - Flamapp.AI Assessment

## 📌 Overview
This project captures live camera frames on Android, sends the frames to native C++
using JNI, processes them using OpenCV (edge detection or grayscale), and displays
the processed output in real-time using OpenGL ES 2.0.

Additionally, a minimal TypeScript-based web viewer displays a sample processed frame.

This project is part of the Flamapp.AI R&D Intern Assessment.

---

## 📁 Project Structure
- **/app** — Android app (Kotlin), Camera2 API, UI
- **/jni** — Native C++ processing code (OpenCV + NDK + JNI)
- **/gl** — OpenGL ES renderer classes
- **/web** — Simple TypeScript web viewer

---

## 🚀 Next Steps
- Phase 2: Camera setup (Camera2 + TextureView/ImageReader)
- Phase 3: JNI bridge
- Phase 4: OpenCV processing
- Phase 5: OpenGL ES rendering
- Phase 6: Full pipeline integration
- Phase 7: Web viewer

Full build instructions, screenshots, and GIFs will be added after implementation.
