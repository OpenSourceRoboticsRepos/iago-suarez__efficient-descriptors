# CLAUDE.md

## What this is

BAD and HashSIFT binary local image descriptors from Suarez, Buenaposada, Baumela, "Revisiting Binary Local Image
Description for Resource Limited Devices" (RA-L 2021, doi 10.1109/LRA.2021.3107024). BAD (Box Average Difference,
added to OpenCV contrib as `cv::xfeatures2d::TEBLID`) compares mean intensities of pairs of boxes in a 32x32 patch;
HashSIFT projects a SIFT-like patch descriptor with a learned matrix and binarizes it. Both were learned with
boosting; this repository ships only the **execution code with the pre-trained parameters** (training code is
licensed separately and not included). Plain C++14 + OpenCV 4, no ROS, no GPU.

## Layout

- `BAD.h/.cpp` - `upm::BAD : cv::Feature2D` (`SIZE_512_BITS`, `SIZE_256_BITS`); the learned box pairs and
  thresholds are hard-coded in `BAD.cpp`. `scale_factor` 1.0 for ORB keypoints (see header for other detectors).
- `HashSIFT.h/.cpp` + `HashSiftWeights256.h`, `HashSiftWeights512.h` (learned projection matrices) and
  `PatchSIFT.h/.cpp` (the SIFT-like patch descriptor HashSIFT projects).
- `homography_demo.cpp` - ORB(1000) detector + BAD512 (or `hashsift`), cross-checked BF Hamming, `findHomography`
  (RHO, 3 px) between `imgs/pattern.jpg` and `imgs/query.jpg`; prints detected/inlier counts, then `imshow` + `waitKey`.
- `stereo_demo.cpp` - same with BAD256/HashSIFT256 and `findFundamentalMat` (RANSAC, 3 px) on two EuRoC MH05
  frames in `imgs/`; only `imshow` output.
- `CMakeLists.txt` - builds both demos (parallel descriptors with OpenCV >= 4) and copies `imgs/` into the build dir.

## Build / run (upstream)

```bash
mkdir build && cd build && cmake .. && make
./homography_demo [hashsift]     # README: 1000 detected, 64 inliers (6.4%) with BAD; ORB gives 2.4%
./stereo_demo [hashsift]         # needs a display
```

## Docker (replication)

- `Dockerfile` (`ubuntu:22.04`, apt OpenCV 4.5.4, Xvfb): builds the upstream CMake targets and
  `docker/headless_demo.cpp` into `/opt/efficient-descriptors/build`; runs as non-root user `demo`. CPU only.
- `docker/headless_demo.cpp` - both upstream pipelines without windows, for BAD512/256, HashSIFT512/256 and ORB:
  prints detected/matched/inlier counts and best-of-5 description time, writes the match images to
  `$DEMO_OUTPUT_DIR` (or an OpenCV temp dir), ends with `[demo] RESULT: PASS|FAIL` (PASS: BAD512 >= 30 homography
  inliers and BAD512, HashSIFT512 beat ORB; every descriptor >= 30 fundamental-matrix inliers and BAD256 beats ORB).
- `docker/run_demo.sh` (default CMD) - runs the unmodified `homography_demo` (BAD and hashsift) under
  `xvfb-run` with `timeout 20` (it blocks in `waitKey`), then `headless_demo`. `SKIP_UPSTREAM=1` skips the first part.

```bash
docker build --progress=plain -t efficient-descriptors .
docker run --rm efficient-descriptors
docker run --rm -v "$PWD/out:/out" -e DEMO_OUTPUT_DIR=/out efficient-descriptors   # keep the images
xhost +local:docker && docker run --rm -it -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix \
    efficient-descriptors ./stereo_demo
```
