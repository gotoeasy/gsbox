# 变换选项

旋转、缩放、平移可任意组合；`-to` 控制执行顺序。

## 最小示例

```bash
# 绕 Z 轴旋转 90°，缩放 0.9，X 轴平移 0.1，顺序 TRS
gsbox x2z -i input.spx -o output.spz -rz 90 -s 0.9 -tx 0.1 -to TRS
```

## 选项表

| 选项 | 作用 | 默认 / 范围 |
|---|---|---|
| `-rx, --rotateX` | 绕 X 轴旋转（度） | — |
| `-ry, --rotateY` | 绕 Y 轴旋转（度） | — |
| `-rz, --rotateZ` | 绕 Z 轴旋转（度） | — |
| `-s, --scale` | 均匀缩放 | `0.001~1000` |
| `-tx, --translateX` | X 轴平移 | — |
| `-ty, --translateY` | Y 轴平移 | — |
| `-tz, --translateZ` | Z 轴平移 | — |
| `-to, --transform-order` | 变换顺序 | `RST` / `RTS` / `SRT` / `STR` / `TRS` / `TSR`，默认 `RST` |

## 注意

- ✅ 变换可作用于任意转换命令，与 `-i` / `-o` 同时使用。
