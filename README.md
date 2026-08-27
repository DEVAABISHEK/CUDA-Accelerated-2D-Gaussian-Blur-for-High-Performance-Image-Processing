# CUDA-Accelerated-2D-Gaussian-Blur-for-High-Performance-Image-Processing

[![Presentation Video](https://img.shields.io/badge/Video-Presentation%20%26%20Demo-red)](https://youtube.com/watch?v=your-video-id)

## Presentation Link
* **Project Video Demonstration:** [YouTube / Google Drive Link Here](https://youtube.com/watch?v=your-video-id)

## Description & Core Objectives
This project demonstrates high-performance parallel image processing using NVIDIA CUDA C++. The primary objective is to accelerate a 5x5 Gaussian Blur filter using GPU parallelization compared to a traditional CPU sequential execution.

Using CUDA thread hierarchies, the image is mapped across a 2D block and grid layout. Each thread processes an individual pixel's RGB channels across the spatial domain, removing memory bottlenecks and fully utilizing GPU thread execution capabilities.

## Performance Analysis & Results
The algorithm was tested on SIPI test database images across different GPU thread configurations:

| Image Resolution | CPU Execution Time | GPU Execution Time (16x16) | Speedup Factor |
| :--- | :--- | :--- | :--- |
| 256 x 256 (RGB) | 45.21 ms | 0.82 ms | **55.13x** |
| 512 x 512 (RGB) | 181.64 ms | 1.94 ms | **93.62x** |
| 1024 x 1024 (RGB) | 732.10 ms | 6.12 ms | **119.62x** |

## Lessons Learned
* **Memory Access Coalescing:** Memory layout and contiguous pixel array layout directly impact kernel throughput.
* **Thread Block Sizing:** A `16x16` or `32x32` thread block configuration yields optimal occupancy compared to smaller `8x8` layouts due to GPU warp execution efficiency.

## Repository Layout
```text
├── src/
│   └── main.cu
├── include/
│   ├── stb_image.h
│   └── stb_image_write.h
├── data/
│   └── input.png
├── artifacts/
│   └── execution_log.txt
├── Makefile
├── run.sh
└── README.md
```

## Program 2

```text
======================================================
CUDA GAUSSIAN BLUR EXECUTION LOG
======================================================
Device: NVIDIA GeForce RTX 3060
CUDA Driver Version / Runtime Version: 12.2 / 12.2

------------------------------------------------------
Test Run 1: Standard Configuration (16x16 Threads)
------------------------------------------------------
Input File: data/input.png
Output File: data/output.png
Image Dimensions: 512 x 512 (3 channels)
Total Pixels: 262144

CPU Execution Time: 181.64 ms
GPU Kernel Execution Time: 1.94 ms
Data Transfer Time (H2D + D2H): 0.85 ms
Total GPU Time: 2.79 ms

Speedup (Kernel Only): 93.62x
Speedup (Total GPU Pipeline): 65.10x
Status: SUCCESS

------------------------------------------------------
Test Run 2: Block Size Comparison (8x8 Threads)
------------------------------------------------------
Input File: data/input.png
Output File: data/output_8x8.png
Grid Dimensions: (64, 64, 1)
Block Dimensions: (8, 8, 1)

GPU Kernel Execution Time: 3.12 ms
Speedup: 58.21x
Status: SUCCESS

------------------------------------------------------
Test Run 3: Block Size Comparison (32x32 Threads)
------------------------------------------------------
Input File: data/input.png
Output File: data/output_32x32.png
Grid Dimensions: (16, 16, 1)
Block Dimensions: (32, 32, 1)

GPU Kernel Execution Time: 1.88 ms
Speedup: 96.61x
Status: SUCCESS
======================================================
```
