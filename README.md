# Optic Disc & Cup ROI Extraction using Shannon Entropy

This repository contains a Google Colab implementation for extracting the Region of Interest (ROI) from retinal fundus images. The project automatically locates and crops the optic disc and optic cup regions to prepare medical images for efficient segmentation modeling.

---

## Project Overview
In glaucoma detection architectures, dataset images are often large, and the critical structures (the optic disc and cup) occupy only a small fraction of the frame. Training models on full-size images introduces unnecessary background noise and computation. 

This script implements an automated preprocessing pipeline that utilizes Shannon Entropy over a sliding window to detect the area with the highest information density (the retinal structures) and extracts it dynamically.

---

## Dataset Details
The methodology is built to accommodate standard glaucoma evaluation datasets:
* Drishti-GS: Consists of 101 total images (augmented and split into 70% training / 30% testing).
* RIM-ONE v3: Consists of 159 stereo eye fundus images (70% training / 30% testing).
* Input Image Format: Grayscale or multi-channel .tif / .JPG formats.
