# URL 输入

`-i` / `--input` 接受 `http://` 和 `https://` URL，可直接从远程读取并转换，无需先下载。

## 最小示例

```bash
gsbox p2z -i https://example.com/model.ply -o output.spz
```

## 说明

- 仅输入支持 URL；`-o` / `--output` 仍为本地文件路径。
- URL 可与其他选项组合使用，例如变换、版本指定：

```bash
gsbox p2z -i https://example.com/model.ply -o output.spz -ov 3 -rz 90
```

## 注意

- 仅支持无需鉴权的开放资源的URL
