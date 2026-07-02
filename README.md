# 🎬 BareMetalPlayer-iOS
A Metal-powered custom video player engine for studying modern media rendering pipelines.

## 📌 Overview
**BareMetalPlayer-iOS** is a custom media engine to analyze the low-level interaction between hardware decoder(`VideoToolbox`) and modern graphics API(`Metal`) in iOS.

The goal of this project is to deconstruct the default platform rendering pipeline (A) and control the entire process via a custom GPU rendering pipeline (B).


## 🔬 Research Motivation
1. **Understanding the limitations of black-box pipeline**: While the standard approach using `AVPlayerLayer` is efficient due to automatic rendering and OS internal YUV-to-RGB conversion, it has limitations, such as blocking direct access to video pixel data for real-time processing or filtering.
2. **Deep Dive into Low-Level H/W and GPU**: I want to understand the machanics of binding the data(`CVPixelBuffer`) just decoded by hardware codec straight to GPU memory.
3. **Measure Performance**: This project aims to measure and analyze the actual hardware resource differences (CPU/GPU usage, memory bandwidth, and frame drops) between "letting the OS handle evrything" and "controlling the GPU directly as a developer"

## 🏗 Architecture

This project implements two distinct pipelines for comparison:

```
[A. Platform Default Pipeline]
Network/File ➔ H/W Decoder ➔ iOS AVPlayerLayer (Black-box) ➔ Display

[B. CorePlayer Custom Pipeline]
Network/File ➔ H/W Decoder ➔ Frame Intercepter (CVPixelBuffer) ➔ GPU Texture Binding 
➔ Custom MSL Shader (YUV->RGB) ➔ MTKView ➔ Display
```

* **Tech Stacks**: Swift, AVFoundation, VideoToolbox, Metal, MetalKit, Metal Shading Language(MSL)
* **Tools**: Xcode Instruments (Time profiler, Metal System Trace)

## 🚀 Milestones

### 📅 Milestone 1: Establish the Baseline (Pipeline A) - v1.0
- [ ] Build a standard HLS(`.m3u8`) streaming player using `AVPlayer`.
- [ ] Analyze baseline resource usage while playing high-resolution (4K/1080p) video.

### 📅 Milestone 2: Intercept Pixel Buffer - v1.1
- [ ] Remove `AVPlayerLayer` and add an `AVPlayerItemVideoOutput` interceptor.
- [ ] Extract `CVPixelBuffer` frames synchronized with `CADisplayLink` refresh cycles and log the pixel format structures.

### 📅 Milestone 3: Add Metal Custom Render (Pipeline B) - v2.0
- [ ] Configure the graphics context based on `MTKView` and bind texture to the GPU via `CVMetalTextureCache`.
- [ ] Write a MSL fragment shader for YUV-to-RGB conversion based on the BT.709 standard and synchronize audio.

### 📅 Milestone 4: GPU Stress Test & Frame Processing - v2.1
- [ ] Increase mathmatical computatinal complexity in the shader (implement a switching structure for real-time effects like Gaussian blur and grayscale filters).
- [ ] Trace GPU clock thresholds and frame drops caused by the increased computational load.


## 📊 Benchmark

> Quantitative resource comsumption measured using Xcode Instruments (Tested with 4K 60fps video).

| Metrics | Milestone 1 (Pipeline A: Auto HW) | Milestone 3 (Pipeline B: Manual Metal) | Milestone 4 (Pipeline B + Blur Filter) |
| --- | --- | --- | --- |
| **FPS (Frames Per Second)** | *60 fps* | *TBD* | *TBD* |
| **CPU Usage (Avg)** | *TBD* | *TBD* | *TBD* |
| **GPU Usage (Avg)** | *TBD* | *TBD* | *TBD* |
| **Memory Bandwidth** | *TBD* | *TBD* | *TBD* |

## 📝 Lessons Learned
[TBD]
