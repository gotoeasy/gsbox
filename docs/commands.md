# 命令路由表

按“输入格式 → 输出格式”索引。每条命令均可直接复制运行。`-i` / `--input` 和 `-o` / `--output` 为必填。

## 输入：.ply
| 输出 | 命令 |
|---|---|
| .splat | `gsbox p2s -i input.ply -o output.splat` |
| .spx | `gsbox p2x -i input.ply -o output.spx` |
| .spz | `gsbox p2z -i input.ply -o output.spz`（`-ov` 可指定输出版本） |
| .sog | `gsbox p2g -i input.ply -o output.sog` |
| .ply（规范化/变换） | `gsbox p2p -i input.ply -o output.ply` |
| .glb | `gsbox ply2glb -i input.ply -o output.glb`（需 KHR_gaussian_splatting；`-of spz` 可生成 SPZ 压缩扩展版本） |

## 输入：.splat
| 输出 | 命令 |
|---|---|
| .ply | `gsbox s2p -i input.splat -o output.ply` |
| .spx | `gsbox s2x -i input.splat -o output.spx` |
| .spz | `gsbox s2z -i input.splat -o output.spz` |
| .sog | `gsbox s2g -i input.splat -o output.sog` |
| .splat（规范化） | `gsbox s2s -i input.splat -o output.splat` |
| .glb | `gsbox splat2glb -i input.splat -o output.glb` |

## 输入：.spx
| 输出 | 命令 |
|---|---|
| .ply | `gsbox x2p -i input.spx -o output.ply` |
| .splat | `gsbox x2s -i input.spx -o output.splat` |
| .spz | `gsbox x2z -i input.spx -o output.spz` |
| .sog | `gsbox x2g -i input.spx -o output.sog` |
| .spx（规范化） | `gsbox x2x -i input.spx -o output.spx` |
| .glb | `gsbox spx2glb -i input.spx -o output.glb` |

## 输入：.spz
| 输出 | 命令 |
|---|---|
| .ply | `gsbox z2p -i input.spz -o output.ply` |
| .splat | `gsbox z2s -i input.spz -o output.splat` |
| .spx | `gsbox z2x -i input.spz -o output.spx` |
| .sog | `gsbox z2g -i input.spz -o output.sog` |
| .spz（规范化） | `gsbox z2z -i input.spz -o output.spz` |
| .glb | `gsbox spz2glb -i input.spz -o output.glb` |

## 输入：.ksplat（只读）
| 输出 | 命令 |
|---|---|
| .ply | `gsbox k2p -i input.ksplat -o output.ply` |
| .splat | `gsbox k2s -i input.ksplat -o output.splat` |
| .spx | `gsbox k2x -i input.ksplat -o output.spx` |
| .spz | `gsbox k2z -i input.ksplat -o output.spz` |
| .sog | `gsbox k2g -i input.ksplat -o output.sog` |
| .glb | `gsbox ksplat2glb -i input.ksplat -o output.glb` |

## 输入：.sog
| 输出 | 命令 |
|---|---|
| .ply | `gsbox g2p -i input.sog -o output.ply`（`-of rgb` 可输出 RGB 点云） |
| .splat | `gsbox g2s -i input.sog -o output.splat` |
| .spx | `gsbox g2x -i input.sog -o output.spx` |
| .spz | `gsbox g2z -i input.sog -o output.spz` |
| .sog（规范化） | `gsbox g2g -i input.sog -o output.sog` |
| .glb | `gsbox sog2glb -i input.sog -o output.glb` |

## 输入：.glb（需 KHR_gaussian_splatting）
| 输出 | 命令 |
|---|---|
| .ply | `gsbox glb2ply -i input.glb -o output.ply` |
| .splat | `gsbox glb2splat -i input.glb -o output.splat` |
| .spx | `gsbox glb2spx -i input.glb -o output.spx` |
| .spz | `gsbox glb2spz -i input.glb -o output.spz` |
| .sog | `gsbox glb2sog -i input.glb -o output.sog` |
| .glb（规范化） | `gsbox glb2glb -i input.glb -o output.glb` |
