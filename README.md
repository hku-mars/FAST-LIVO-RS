<div align="center">
  <h1>FAST-LIVO-RS</h1>
  <h2>Rolling-Shutter Aware LiDAR-Inertial-Visual Odometry</h2>
  <h3>IEEE Robotics and Automation Letters · Accepted 2026</h3>
  <p>
    Haoda Zhu, Xiangyu Hong, Chunran Zheng, Haotian Li, and Fu Zhang
  </p>
  <p><a href="#highlights"><img src="./assets/fast-livo-rs-mark.svg" width="62" height="62" alt="FAST-LIVO-RS logo"></a></p>
  <p>
    <a href="https://haodazhu.com/projects/fast-livo-rs/"><img src="./assets/badge-project.svg" alt="Project overview" height="28"></a>
    <a href="./paper/FAST-LIVO-RS.pdf"><img src="./assets/badge-paper.svg" alt="Accepted author manuscript PDF" height="28"></a>
    <a href="https://doi.org/10.1109/LRA.2026.3747596"><img src="./assets/badge-ieee.svg" alt="IEEE Xplore publication" height="28"></a>
    <a href="https://arxiv.org/abs/2611.40722"><img src="./assets/badge-arxiv.svg" alt="arXiv: 2611.40722" height="28"></a>
    <a href="https://www.youtube.com/watch?v=Ypafai8EIiM"><img src="./assets/badge-youtube.svg" alt="YouTube: FAST-LIVO-RS project film" height="28"></a>
    <a href="https://b23.tv/BK7v7yv"><img src="./assets/badge-bilibili.svg" alt="Bilibili: FAST-LIVO-RS project film" height="28"></a>
  </p>
</div>

## Updates

- **Dec. 3, 2026** — Code access requests: a first batch of requests has already been reviewed and answered. GitHub limits how many repository invitations we can send over a given period, so the remaining requests will be approved over the next few days rather than all at once. If your request has not been approved after a long wait, please contact us at [haodazhumars@connect.hku.hk](mailto:haodazhumars@connect.hku.hk).
- **Dec. 1, 2026** — Added the [accepted author manuscript](./paper/FAST-LIVO-RS.pdf), experimental figures, and [demonstration video](./assets/fast-livo-rs-demo.mp4) to this showcase.
- **Oct. 4, 2026** — The paper was accepted by IEEE Robotics and Automation Letters.

## Source Code

The source code is distributed separately. To request access, please fill out the [FAST-LIVO-RS Code Access Request form](https://docs.google.com/forms/d/e/1FAIpQLSdiD7t7zaB4rsyErNuiqf-X47nmAFesaXIeQpsPEPPOmgj5ag/viewform). Requests are reviewed individually.

## Highlights

### Every image row has its own pose

A rolling-shutter (RS) camera exposes image rows sequentially. Under fast motion, treating the whole frame as a single global-shutter (GS) pose introduces inconsistent visual measurements. FAST-LIVO-RS extends the sequential LiDAR-then-visual ESIKF pipeline of FAST-LIVO2 with row-time geometry throughout state estimation and visual-map management.

![FAST-LIVO-RS system overview: adaptive state augmentation, row-consistent visual update, and RS-consistent visual map management](./assets/system-overview.webp)

- **Adapt to intra-frame motion.** Insert covariance-coupled pose clones during IMU propagation, allocating temporal support according to estimated angular and linear acceleration.
- **Update at the observed row.** Find each point's image row by fixed-point row-time projection, then distribute its photometric Jacobian to the neighboring trajectory knots.
- **Keep the visual map consistent.** Use row-specific geometry for map retrieval, patch maintenance, and reference-frame updates.

### Sharper point-cloud colorization

Color assignment uses the same row-time projection as the visual update. The manuscript's comparisons show sharper wall text, cleaner mural boundaries, and less ghosting at high-contrast edges than FAST-LIVO2 processing the same RS images under a GS assumption.

![Point-cloud colorization comparison between FAST-LIVO-RS and FAST-LIVO2 on rolling-shutter images](./assets/colorization-comparison.webp)

### Rolling-shutter-aware reconstruction

With a fixed 3DGUT reconstruction backend, FAST-LIVO-RS supplies estimated row-time camera poses. In the synchronized RS/GS experiment, its RS-camera odometry–reconstruction pipeline approaches the quality of FAST-LIVO2 using the GS camera and improves on FAST-LIVO2 using RS images.

![Reconstruction comparison: FAST-LIVO-RS with RS images, FAST-LIVO2 with RS images, FAST-LIVO2 with synchronized GS images, and the reference image](./assets/reconstruction-comparison.webp)

*From the manuscript: (A) FAST-LIVO-RS + RS, (B) FAST-LIVO2 + RS, (C) FAST-LIVO2 + GS, (D) reference. All three pipelines use 3DGUT. The synchronized RS and GS cameras have different optical centers, so their reference views are temporally corresponding but not strictly pose-aligned.*

### Image undistortion

Row-dependent homographies compensate the dominant rotational distortion during readout, producing a GS-equivalent image at the end pose. This is rotational compensation, not full translational or lens-distortion correction.

![Rolling-shutter image undistortion examples: raw RS frames above and undistorted outputs below](./assets/undistortion-examples.webp)

*Black regions are invalid pixels whose remapped source coordinates fall outside the measured image.*

### Demonstration

[![FAST-LIVO-RS demonstration preview](./assets/demo-preview.webp)](./assets/fast-livo-rs-demo.mp4)

[Watch the FAST-LIVO-RS demonstration (MP4)](./assets/fast-livo-rs-demo.mp4)

## Dataset

The self-collected **AVIA+RS** and **JT+RS** datasets are planned for future public release, together with calibrated extrinsics. They are **not yet publicly downloadable**; download links will be added here when the release opens.

The manuscript evaluates nine handheld indoor/outdoor sequences: three AVIA+RS sequences with a Livox Avia LiDAR and six JT+RS sequences with a Hesai JT128 LiDAR, both using a 6 MP RS camera. Two JT+RS sequences include motion-capture ground truth. The paper also reports evaluation on four GrandTour sequences and a synchronized RS/GS-camera comparison.

## Citation

If you use FAST-LIVO-RS in your research, please cite the accepted author manuscript:

```bibtex
@article{zhu2026fastlivors,
  author  = {Zhu, Haoda and Hong, Xiangyu and Zheng, Chunran
             and Li, Haotian and Zhang, Fu},
  title   = {Rolling-Shutter Aware {LiDAR}-Inertial-Visual Odometry},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2026},
  note    = {Accepted October 4, 2026; author manuscript}
}
```
