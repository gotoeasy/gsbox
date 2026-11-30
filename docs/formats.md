# 格式读写矩阵

| 格式 | 读 | 写 | Agent 注意 |
|---|---|---|---|
| `.ply` | ✅ | ✅ | INRIA 原生格式，最通用，文件非常大 |
| `.splat` | ✅ | ✅ | 兼容性好，文件较大 |
| `.spx` | ✅ | ✅ | 压缩率很高，支持渐进加载，适合大文件；有 `-q` / `-bs` / `-bf` 等专用选项 |
| `.spz` | ✅ | ✅ | 压缩率高，`-ov` 可指定输出版本 |
| `.sog` | ✅ | ✅ | 压缩率很高，社区使用广泛 |
| `.glb` | ✅ | ✅ | **必须带 `KHR_gaussian_splatting` 扩展**；`-of spz` 可写 SPZ 压缩扩展版本 |
| `.compressed.ply` | ✅ | ❌ | **只读**，不可作为输出 |
| `.ksplat` | ✅ | ❌ | **只读**，不可作为输出 |
| `lod-meta.json` | ✅ | ✅ | LOD 流式加载元数据 |

## 红线
- 不要向 `.compressed.ply` 或 `.ksplat` 写入。
- 不要转换不带 `KHR_gaussian_splatting` 的 `.glb`。
