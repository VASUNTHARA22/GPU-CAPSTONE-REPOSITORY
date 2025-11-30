# GPU-CAPSTONE-REPOSITORY
# KMeans Computation on Images using NVIDIA CUFFT Signal Processing with CUDA

# Overview

This project demonstrates how to apply GPU-accelerated signal processing techniques using the CUDA cuFFT library to perform frequency-domain transformations on 2D images. The primary objective is to perform forward and inverse FFTs for tasks such as:


# REPOSITORY  STRUCTURE 
```
GPU-CAPSTONE-REPOSITORY/
│
├── bin/                 → Compiled executables (.o, binaries)
│   └── cuda_K-means.o
│
├── data/                → Example datasets and input files
│   └── (image data placed here)
│
├── images/              → .pgm input dataset (10+ large images)
│
├── lib/                 → Header files (.h)
│
├── src/  
│   ├── common.h
│   ├── cuda_K-means.cu           → Main CUDA implementation
│   ├── cuda_runtime.h
│   ├── imageRotationNPP.cpp      → (NPP-based rotation example)
│   ├── stb_image.h
│   ├── stb_image_write.h
│   └── timer.h
│
├── Makefile or CMakeLists.txt    → Project build scripts
├── run.sh                        → Automated run script
├── INSTALL                       → Installation steps
└── README.md                     → Project documentation
```
 # Key Features: 
✅ GPU Frequency-Domain Processing

Fast Fourier Transform (FFT)

Inverse FFT (IFFT)

Magnitude spectrum extraction

Masking and filtering in frequency domain

Reconstruction to spatial domain

✅ Image Segmentation via K-Means

GPU-accelerated K-Means clustering

Supports color and grayscale images

Optional FFT pre-processing to enhance segmentation

✅ Optimized CUDA Implementation

Shared memory optimization

Coalesced global memory access

Stream-based execution for overlapping compute & memory transfers

✅ Optional NPP Support

The project includes an additional file:
```
src/imageRotationNPP.cpp

```
# Installation
On Linux (Ubuntu/Debian):
```
sudo apt install nvidia-cuda-toolkit
sudo apt install nvidia-driver-<version>
sudo apt install nvidia-smi
```
# Building the Project
Linux (Makefile):
```
cd <project_dir>
make
```
Running the Program
Default Execution:
```
./cuda_K-means
```

Using run.sh:
```
make run
```

# Running NPP Rotation Example:
```
./bin/imageRotationNPP --input data/Lena.png --output data/Lena_rotated.png
```

# Cleaning Build Files
```
make clean
```


This removes all binaries in the bin/ directory.

# Enhancements Added to the Project

To improve the project’s practical usage and educational value, the following enhancements have been added:

⭐ 1. Detailed, professional documentation

Improved formatting, clearer structure, better explanation of components.

⭐ 2. Added explanation of FFT + K-Means pipeline

Helps users understand the connection between frequency-domain processing and segmentation.

⭐ 3. Clarified OS support, dependencies, and SM architecture coverage
⭐ 4. Added optimized CUDA implementation notes

Highlights performance strategies implemented (shared memory, coalescing, overlapping).

⭐ 5. Added build flags and examples for cross-compilation
⭐ 6. Clearer instructions for NPP optional module

Separated from the main workflow to avoid confusion.


