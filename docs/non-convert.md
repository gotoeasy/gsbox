# 非转换命令

| 命令 | 用途 | 典型调用 |
|---|---|---|
| `info` | 查看文件信息（格式、点数、SH 阶数、元数据） | `gsbox info -i input.ply` |
| `join` | 合并多个模型为一个输出（支持混合输入格式） | `gsbox join -i a.ply -i b.splat -o out.spx` |
| `cut` | 按 LOD 层级切分，生成 `lod-meta.json` | `gsbox cut -i lod0.ply -l 0 -i lod1.ply -l 1 -o lod-meta.json` |
| `autocut` | 自动生成层级数据并创建 LOD | `gsbox autocut -i input.ply -o lod-meta.json` |
| `ps` | 将 splat 数据打印为文本布局 | `gsbox ps -i input.splat -o output.txt` |
