# Multi-Modal Brain Segmentation & Quantitative Morphometry Pipeline

An advanced computer vision and computational neuroanatomy pipeline engineered in Python. The architecture deconstructs multi-modal neurological streams—specifically classical intensity thresholding on radiological T2-MRI data alongside color-space isolation and topological parsing on histological cytoarchitectural (Nissl-stained) brain matrices.

---

## 🚀 Key Architectural Components

### 1. Radiological Ingestion Framework (Tracks 1 & 2)
- Parses continuous grayscale voxel intensities from structural MRI datasets.
- Leverages adaptive thresholding bounds coupled with mathematical morphology (`cv2.MORPH_OPEN` with static kernels) to isolate macro-structural white/gray matter boundaries while cleanly eliminating background imaging artifacts and high-frequency noise.

### 2. Cytoarchitectural Staining Isolation (Tracks 3 & 4)
- Converts structural datasets from color-vulnerable standard RGB matrices into **Hue-Saturation-Value (HSV)** spaces.
- Isolates chemical signatures natively by targeting the distinct violet-purple spectrum of the Nissl dye, decoupling chemical density segmentation from variations in illumination or exposure.
- Implements automated boundary tracking using structural ellipse contours to find continuous morphological tissue strings.

### 3. Topological Envelope Optimization & Quantification (Tracks 5 & 6)
- Establishes mathematical **Convex Hulls** to construct tight, optimized envelopes wrapping isolated cellular arcs.
- Employs coordinate spatial heuristics to successfully isolate deep subcortical structures (like the Thalamus and Hippocampus) from surrounding cortical layers sharing matching chemical profiles.
- Generates precise pixel-level footprints and dynamically evaluates dataset structural integrity by calculating a **Bilateral Asymmetry Index** across the physical hemispheric midline.

---

## 📁 Repository Structure

```text 
brain-image-annotation-pipeline/
│
├── data/
│   ├── brain_mri.jpg                      # Raw T2-Weighted Radiological Stream
│   └── allen_nissl.jpg                    # Raw Microscopic Histology Slice
│
├── notebooks/
│   └── neuro_annotation_pipeline.ipynb    # Clean, fully documented pipeline notebook
│
├── requirements.txt                       # Environment dependency mapping
└── README.md                              # Professional project documentation

```


# 💡 Methodological Limitations & Future Scale
While this classical computer vision framework acts as a highly effective automated segmentation baseline, it relies on static spatial coordinate heuristics that are vulnerable to extreme physical slicing skew or rotational tilt.

Core Mitigation Strategy:
Future iterations of this repository will scale to handle high-throughput corporate datasets by replacing manual quadrant boundaries with Deformable Image Registration (via SimpleITK / ANTsPy) to map the standardized 3D Allen Common Coordinate Framework (CCFv3) template straight onto target subjects, alongside fine-tuning deep convolutional frameworks (U-Net architectures) for automated semantic tissue segmentation.
