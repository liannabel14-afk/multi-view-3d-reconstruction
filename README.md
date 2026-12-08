# Multi-view 3D Reconstruction

I reconstructed a LEGO Mercedes Formula 1 car from multiple photographs using [COLMAP](https://colmap.github.io/) and [ZipSplat](https://github.com/cvg/ZipSplat). COLMAP produced sparse and dense point clouds. ZipSplat produced a Gaussian-splatting scene that I rendered along a camera path.

| COLMAP dense reconstruction | ZipSplat rendering |
| --- | --- |
| ![COLMAP dense point cloud of the LEGO car](colmap-dense.jpg) | ![ZipSplat rendering of the LEGO car](zipsplat.jpg) |
| [Point cloud orbit](colmap-dense.mp4) | [Fly-through with camera path](zipsplat-flythrough.mp4) |

## COLMAP sparse reconstruction

| Capture | Registered images | Sparse 3D points | Mean track length | Mean reprojection error |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 30/30 | 13,609 | 3.016 | 1.287 px |
| Revised | 51/51 | 6,202 | 3.609 | 0.918 px |

Both captures registered every input image. The revised capture produced fewer sparse points and a clearer outline of the car, with about 29% lower mean reprojection error. The two runs used different photo sets, so the reprojection errors describe their respective sparse fits. [Full metrics](metrics.csv)

In the previews, ZipSplat renders the tyres and bodywork more continuously. This is a visual comparison of the two outputs.
