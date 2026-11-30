<p align=center>
<img src="https://gotoeasy.github.io/3dgs/gsbox.jpg"/>
</p>


# gsbox

A cross-platform command-line tool for 3D Gaussian Splatting, focusing on format conversion and optimization.

<br>

<p align="center">
    <a href="https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/"><img src="https://img.shields.io/badge/model-3DGS-brightgreen.svg"></a>
    <a href="https://github.com/gotoeasy/gsbox/releases/latest"><img src="https://img.shields.io/github/release/gotoeasy/gsbox.svg"></a>
    <a href="https://github.com/gotoeasy/gsbox/blob/master/LICENSE"><img src="https://img.shields.io/github/license/gotoeasy/gsbox"></a>
<p>

## Features
- [x] Conversion between file formats, supporting `.ply`, `.splat`, `.spx`, `.spz`, `.sog`, and `.glb` (only glb files with `KHR_gaussian_splatting` extension are supported)
- [x] Viewing file information for `.ply`, `.splat`, `.spx`, `.spz`, `.sog`, `.ksplat`, and `.glb` files
- [x] Supports data transformation (Rotation, Scale, Translation)
- [x] Supports merging multiple model files into one
- [x] Supports generating LOD (lod-meta.json) format
- [x] Supports automatically generating hierarchical data and creating LOD (lod-meta.json) format. 

<br>


| Format            | Read                  | Write                | Reference                                                                             |
|-------------------|-----------------------|----------------------|---------------------------------------------------------------------------------------|
| `.ply`            | &#9745;               | &#9745;              | [Link](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)                     |
| `.compressed.ply` | &#9745;               |                      | [Link](https://github.com/playcanvas/supersplat)                                      |
| `.splat`          | &#9745;               | &#9745;              | [Link](https://github.com/antimatter15/splat)                                         |
| `.spx`            | &#9745;               | &#9745;              | [Link](https://github.com/reall3d-com/Reall3dViewer/blob/main/SPX_EN.md)              |
| `.spz`            | &#9745;               | &#9745;              | [Link](https://github.com/nianticlabs/spz)                                            |
| `.ksplat`         | &#9745;               |                      | [Link](https://github.com/mkkellogg/GaussianSplats3D)                                 |
| `.sog`            | &#9745;               | &#9745;              | [Link](https://developer.playcanvas.com/user-manual/gaussian-splatting/formats/sog/)  |
| `lod-meta.json`   | &#9745;               | &#9745;              | [Link](https://developer.playcanvas.com/user-manual/gaussian-splatting/formats/streamed-sog/)  |
| `.glb`            | &#9745;               | &#9745;              | [Link1](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_gaussian_splatting)  [Link2](https://github.com/KhronosGroup/glTF/pull/2531)  |


<br>

#### Docs
- [Docs(By Zread AI)](https://zread.ai/gotoeasy/gsbox)
- [llms.txt](https://raw.githubusercontent.com/gotoeasy/gsbox/refs/heads/main/llms.txt)


<br>

## `.spx`
- The `.spx` format is flexible, expandable, and supports proprietary data protection. It incorporates encoding methods from `.splat`, `.spz` and `.sog` formats and adds block compression processing. It supports progressive loading and is suitable for large file models.
- For detailed information about the `.spx` format, please refer to [SPX Specification](https://github.com/reall3d-com/Reall3dViewer/blob/main/SPX_EN.md)
- To render and view models in the `.spx` format, you can use [Reall3dViewer](https://github.com/reall3d-com/Reall3dViewer). This viewer is built on Three.js and supports features such as marking, measurements, etc.

## Usage
```shell
Usage:
  gsbox [options]

Options:
  p2s, ply2splat                     convert ply to splat
  p2x, ply2spx                       convert ply to spx
  p2z, ply2spz                       convert ply to spz
  p2g, ply2sog                       convert ply to sog
  p2p, ply2ply                       convert ply to ply
  ply2glb                            convert ply to glb (3DGS)
  s2p, splat2ply                     convert splat to ply
  s2x, splat2spx                     convert splat to spx
  s2z, splat2spz                     convert splat to spz
  s2g, splat2sog                     convert splat to sog
  s2s, splat2splat                   convert splat to splat
  splat2glb                          convert splat to glb (3DGS)
  x2p, spx2ply                       convert spx to ply
  x2s, spx2splat                     convert spx to splat
  x2z, spx2spz                       convert spx to spz
  x2g, spx2sog                       convert spx to sog
  x2x, spx2spx                       convert spx to spx
  spx2glb                            convert spx to glb (3DGS)
  z2p, spz2ply                       convert spz to ply
  z2s, spz2splat                     convert spz to splat
  z2x, spz2spx                       convert spz to spx
  z2g, spz2sog                       convert spz to sog
  z2z, spz2spz                       convert spz to spz
  spz2glb                            convert spz to glb (3DGS)
  k2p, ksplat2ply                    convert ksplat to ply
  k2s, ksplat2splat                  convert ksplat to splat
  k2x, ksplat2spx                    convert ksplat to spx
  k2z, ksplat2spz                    convert ksplat to spz
  k2g, ksplat2sog                    convert ksplat to sog
  ksplat2glb                         convert ksplat to glb (3DGS)
  g2p, sog2ply                       convert sog to ply
  g2s, sog2splat                     convert sog to splat
  g2x, sog2spx                       convert sog to spx
  g2z, sog2spz                       convert sog to spz
  g2g, sog2sog                       convert sog to sog
  sog2glb                            convert sog to glb (3DGS)
  glb2ply                            convert glb (3DGS) to ply
  glb2splat                          convert glb (3DGS) to splat
  glb2spx                            convert glb (3DGS) to spx
  glb2spz                            convert glb (3DGS) to spz
  glb2sog                            convert glb (3DGS) to sog
  glb2glb                            convert glb (3DGS) to glb (3DGS)
  ps,  printsplat                    print data to text file like splat format layout
  cut                                cut the input model files into LOD format
  autocut                            auto cut the input model files into LOD format
  join                               join the input model files into a single output file
  info <file>                        display the model file information
  -i,  --input <file>                specify the input file
  -o,  --output <file>               specify the output file
  -q,  --quality <num>               specify the quality(1~9) for spx|spz|sog output, default is 5
  -ct, --compression-type <type>     specify the compression type(0:gzip,1:xz) for spx output
  -c,  --comment <text>              specify the comment for ply/spx output
  -a,  --alpha <num>                 specify the minimum alpha(0~255) to filter the output splat data
  -bs, --block-size <num>            specify the block size(4096~16000000) for spx output (default is 90000)
  -bf, --block-format <num>          specify the block data format(22|23|220|230) for spx output (default is 220)
  -sh, --shDegree <num>              specify the SH degree(0~3) for output
  -f1, --is-inverted <bool>          specify the header flag1(IsInverted) for spx output, default is false
  -rx, --rotateX <num>               specify the rotation angle in degrees about the x-axis for transform
  -ry, --rotateY <num>               specify the rotation angle in degrees about the y-axis for transform
  -rz, --rotateZ <num>               specify the rotation angle in degrees about the z-axis for transform
  -s,  --scale <num>                 specify a uniform scaling factor(0.001~1000) for transform
  -tx, --translateX <num>            specify the translation value about the x-axis for transform
  -ty, --translateY <num>            specify the translation value about the y-axis for transform
  -tz, --translateZ <num>            specify the translation value about the z-axis for transform
  -to, --transform-order <RST>       specify the transform order (RST/RTS/SRT/STR/TRS/TSR), default is RST
  -ov, --output-version <num>        specify the output versions for spx|spz|sog, default is newest
  -ki, --kmeans-iterations <num>     specify the kmeans iterations (5~50), default is set by quality level
  -kn, --kmeans-nearest-nodes <num>  specify the kmeans nearest nodes (10~200), default is set by quality level
  -l,  --lod <num>                   specify the LOD level of the input file
  -ll, --lod-levels <num>            specify the LOD levels(3~7) for autocut, default is 5")
  -cs, --cut-size <num>              specify the cut size(1000~100000) of each node, default is 30000
  -of, --output-format <string>      specify the output format(sog|meta.json) for LOD, default is sog
  -e,  --environment <file>          specify the environment file for LOD
  -v,  --version                     display version information
  -h,  --help                        display help information
```


## Examples
```shell
# Convert the ply to spx without saving SH coefficients and add custom comments.
gsbox ply2spx -i /path/to/input.ply -o /path/to/output.spx -c "your comment here" -sh 0
```

```shell
# Convert the ply to spz version 3.
gsbox p2z -i /path/to/input.ply -o /path/to/output.spz -ov 3
```

```shell
# Convert the ksplat to spz version 4.
gsbox k2z -i /path/to/input.ksplat -o /path/to/output.spz -ov 4
```

```shell
# Convert the splat to spx with options.
gsbox s2x -i /path/to/input.splat -o /path/to/output.spx -c "your comment" -bs 10240 -ct xz
```

```shell
# Convert the spx to spz with options.
gsbox x2z -i /path/to/input.spx -o /path/to/output.spz -sh 0 -rz 90 -s 0.9 -tx 0.1 -to TRS
```

```shell
# Convert the ply to sog.
gsbox p2g -i /path/to/input.ply -o /path/to/output.sog
```

```shell
# Convert the sog to spx.
gsbox g2x -i /path/to/input.sog -o /path/to/output.spx
gsbox g2x -i /path/to/meta.json -o /path/to/output.spx
```

```shell
# Convert the ply to glb with KHR_gaussian_splatting extension.
gsbox ply2glb -i /path/to/input.ply -o /path/to/output.glb

# Convert the ply to glb with KHR_gaussian_splatting_compression_spz_2 extension.
gsbox ply2glb -i /path/to/input.ply -o /path/to/output.glb -of spz
```

```shell
# Convert the sog to RGB point cloud.
gsbox sog2ply -i input.sog -o output.ply -of rgb
```

```shell
# join the input model files into a single output file
gsbox join -i a.ply -i b.splat -i c.spx -i d.spz -i e.ksplat -i f.sog -i meta.json -o output.spx
```

```shell
# Generating LOD format.
gsbox cut -i lod0.ply -l 0 -i lod1.ply -l 1 -i lod2.ply -l 2 -o /path/to/lod-meta.json
```

```shell
# automatically generating hierarchical data and creating LOD (lod-meta.json) format.
gsbox autocut -i input.ply -o /path/to/lod-meta.json
```

```shell
# print data to text file like splat format layout
gsbox ps -i /path/to/input.spx -o /path/to/output.txt
```

```shell
# Inspect the header information of the spx file
gsbox info -i /path/to/file.spx
```


## Update History & binary files
https://github.com/gotoeasy/gsbox/releases
