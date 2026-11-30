# LOD 工作流

`cut` 和 `autocut` 生成 `lod-meta.json`，用于流式加载。

## 最小工作流：autocut

```bash
gsbox autocut -i input.ply -o lod-meta.json
```

默认输出格式为 `sog`；如需同时生成 `lod-meta.json`，使用 `-of meta.json`。

## 手工分层：cut

```bash
gsbox cut -i lod0.ply -l 0 -i lod1.ply -l 1 -i lod2.ply -l 2 -o lod-meta.json
```

## 关键选项

| 选项 | 作用 | 默认 / 范围 |
|---|---|---|
| `-l, --lod` | 输入文件的 LOD 层级（cut 用） | — |
| `-ll, --lod-levels` | 指定 LOD 层级数（autocut 用） | — |
| `-cs, --cut-size` | 每个节点的切分大小 | `1000~100000`，默认 `30000` |
| `-of, --output-format` | LOD 输出格式（`sog` / `meta.json`） | 默认 `sog` |
| `-e, --environment` | LOD 环境文件 | — |

## 注意

- `autocut` 自动生成层级数据；`cut` 需要手动指定每层的 `-i` 和 `-l`。
