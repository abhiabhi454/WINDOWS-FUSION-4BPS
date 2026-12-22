# Window Fusion 4BPS: façade image stitching and rectification

Stitching and rectifying street-level façade photos (OpenCV: ORB/SIFT features, manual control points, RANSAC homographies) so that windows can be detected and fused into 3D building models for building performance simulation (BPS) and life cycle assessment (LCA).

<p align="center">
  <img src="docs/figures/stitched_facade_appendix.png" width="620" alt="Two rectified Google Street View images of a TUM building façade stitched into one view">
  <br><em>Two rectified Street View images of the case-study façade, stitched into one view. The report shows this in Appendix I as the target result for the stitching step. Imagery © Google.</em>
</p>

> **Context:** TUM Software Lab 2024 (Chair of Computational Modeling and Simulation), a three-person team project. The report splits the coding work by person. **My coding part was stitching the rectified façade images**, and that is the code in this repository. I also wrote report chapters 1, 2, 5 and 6. The other parts of the pipeline (Street View image retrieval, façade segmentation, rectification, window detection, 3D fusion) were built by teammates. Their code is **not** in this repo. They are described below only to explain where stitching fits.

## Problem and motivation

When existing buildings are reconstructed in 3D from point clouds, windows are often missing or inaccurate, even though they strongly affect energy and LCA results. The project instead takes windows from 2D façade images, from Google Street View or a smartphone, and maps them onto the reconstructed 3D model. One street-level image rarely shows a whole façade, and the images are distorted in perspective: Street View images were taken at a 30° pitch and are 640 × 640 px (report, pp. 17 and 25). The images therefore have to be rectified and then stitched before windows can be detected across the full façade.

## Pipeline

```mermaid
flowchart LR
    A["Façade images<br/>(Street View API / smartphone)"] --> B["Façade segmentation<br/>(Segment Anything)"]
    B --> C["Rectification<br/>(straight-line based, chosen)"]
    C --> D["Overlap detection<br/>+ stitching"]
    D --> E["Window detection<br/>(DeepWindows, Mask R-CNN)"]
    E --> F["2D → 3D coordinate<br/>transformation"]
    F --> G["Encoding into CAALA JSON<br/>→ LCA"]

    style D fill:#ffe9b3,stroke:#c98a00,stroke-width:2px
```

The highlighted step, distortion correction plus stitching, is what this repository's notebooks implement. The report states that overlap detection and stitching were **not fully integrated** in the final pipeline because of time constraints. The later steps were run on façades that fit in a single image (report, Sec. 3.2.3, p. 21; Sec. 4.2, p. 29).

<details>
<summary>Full framework figure from the report (Fig. 3.1)</summary>
<p align="center"><img src="docs/figures/pipeline_overview.png" width="520" alt="Overall framework: façade image acquisition, processing, window detection and 3D fusion"></p>
</details>

## Methods in this repository

| # | Notebook | What it does |
|---|----------|--------------|
| 01 | `01_distortion_correction_vertical_projection.ipynb` | Corrects lens distortion (`cv2.undistort` with an assumed pinhole model, k1 = −0.2, k2 = 0.1), crops to the valid ROI, applies a 4-point perspective warp and places the result on a padded vertical canvas |
| 02 | `02_rectify_and_concatenate.ipynb` | Rectifies two images with hard-coded 4-point references and joins them side by side (`cv2.hconcat`). This is a baseline with no overlap handling |
| 03 | `03_auto_stitching_orb_bf_ransac.ipynb` | Builds a cumulative mosaic of 9 Street View façade images: undistortion, ORB keypoints, brute-force Hamming matching with cross-check, and a RANSAC homography (reprojection threshold 5 px) |
| 04 | `04_stitching_orb_flann.ipynb` | Stitches three rectified images using ORB (500 features), FLANN-LSH matching, Lowe's ratio test (0.7) and RANSAC homographies. Images are downscaled to 30 % for speed |
| 05 | `05_stitching_sift_flann.ipynb` | Same as 04, but with SIFT descriptors and a FLANN KD-tree at full resolution |
| 06 | `06_stitching_manual_control_points.ipynb` | Interactive version: the user clicks at least 4 matching points in two images, and a RANSAC homography is computed from them. Fallback for façades with repetitive texture, where automatic matches are ambiguous |
| 07 | `07_stitching_manual_control_points_edges.ipynb` | Same as 06, but points are picked along façade edges and drawn as markers while picking |

**Comparison:** The repository has no quantitative comparison of ORB, SIFT and manual control points. Notebooks 04 and 05 show their result in a `cv2.imshow` window and store no outputs. Notebooks 06 and 07 are interactive. The trade-offs are only qualitative. ORB with FLANN-LSH is fast. SIFT is slower and more robust to scale changes. Manual control points avoid the mismatches that come from repeated window patterns, but they need a person to pick the points.

## Results reported for the team pipeline

All numbers below come from the project report. They describe the **whole team pipeline**, not the stitching code alone.

**Rectification** (teammates' work; report Sec. 4.2, Fig. 4.7, p. 29). The team compared straight-line-based rectification with two document-dewarping networks, DocScanner and UVDoc. Straight-line-based rectification worked best on façades and was used in the later steps.

<p align="center"><img src="docs/figures/rectification_comparison.png" width="760" alt="Rectification comparison: straight-line based vs DocScanner vs UVDoc"></p>

**Window detection and 3D fusion** (teammates' work; report Table 5.1, p. 32, and p. 33). The test was a case-study building at TUM with 6 façades:

| Metric (report Table 5.1, summary row) | Manual | Automated | Difference |
|---|---|---|---|
| Window count | 124 | 118 | 6 |
| "Area with openings" (m²) | 3,129.78 | 3,125.43 | 4.35 (0.14 %) |

The total façade area is reported as 3,482.35 m². How to read these figures:

- The report text calls 3,129.78 vs 3,125.43 m² the window opening area. The values in that column are close to the gross façade areas, though, so they work better as a façade-level consistency check than as a measure of window-level accuracy.
- The summary-row areas are about 48.4 m² larger than the sum of the six façade rows listed. This suggests one façade without windows is missing from the table.

<p align="center"><img src="docs/figures/window_fusion_3d.png" width="760" alt="3D building before and after window fusion (red: fused windows)"></p>
<p align="center"><em>Simplified 3D building before and after window fusion (report Fig. 4.9). Red rectangles are the fused windows.</em></p>

## Repository structure

```
.
├── notebooks/
│   ├── 01_distortion_correction_vertical_projection.ipynb
│   ├── 02_rectify_and_concatenate.ipynb
│   ├── 03_auto_stitching_orb_bf_ransac.ipynb
│   ├── 04_stitching_orb_flann.ipynb
│   ├── 05_stitching_sift_flann.ipynb
│   ├── 06_stitching_manual_control_points.ipynb
│   └── 07_stitching_manual_control_points_edges.ipynb
├── docs/figures/          # figures taken from the project report
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

The input images are **not included**, because they are Google Street View captures. The notebooks expect them in the working directory:

- `facade_point_1.jpg` … `facade_point_9.jpg`: raw Street View images, used by notebooks 01–03
- `corrected_1.jpg`, `corrected_2.jpg`, `corrected_4.jpg`, `corrected_6.jpg`: rectified images, used by notebooks 04–07

Notebooks 04–07 open OpenCV GUI windows, so they need a desktop session and `opencv-python`, not the headless build. In notebooks 06 and 07, click the corresponding points in both windows and then press `q`.

## Limitations

- **Stitching was not integrated** into the final team pipeline. The report shows the stitched façade only as a target result (Appendix I).
- The camera intrinsics and distortion coefficients in notebooks 01–03 are **assumed, not calibrated** (fx = fy = 800, principal point (320, 240)). In notebook 01, the perspective warp maps the ROI corners onto themselves, so in practice that step only crops and pads.
- The images are composited by overwriting, with no blending or seam optimisation, and errors build up when homographies are chained across many images.
- Repetitive window patterns produce ambiguous feature matches. That is why the manual control-point variants exist.
- The notebooks use hard-coded file names and do not save their stitched outputs or match statistics, so the methods cannot be compared quantitatively.
- The code is notebook-only and has no tests.
