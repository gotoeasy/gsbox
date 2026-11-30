# 快速开始

gsbox 是**单个静态二进制文件，零依赖、跨平台**。下载后即可运行，无需安装 Go、编译器、运行时或任何第三方库。

## 获取

从官方 Releases 下载对应平台的预编译二进制：

```text
https://github.com/gotoeasy/gsbox/releases
```

解压后得到单个可执行文件（Windows 为 `gsbox.exe`，Linux / macOS 为 `gsbox`）。

## 运行

```bash
# Linux / macOS：首次赋予执行权限
chmod +x gsbox
./gsbox -h

# Windows
gsbox.exe -h
```

## 验证

```bash
gsbox -h                # 确认可执行并查看完整命令列表
gsbox info -i input.ply # 参看文件模型信息，如点数、SH 阶数等
```

## 最小完整流程

```bash
gsbox info -i input.ply               # 1. 确认输入
gsbox p2z -i input.ply -o output.spz  # 2. 转换（PLY → SPZ）
gsbox info -i output.spz              # 3. 查看输出
```

这是一条可复制的端到端链路，覆盖“检查 → 转换 → 验证”三步。

## 对 Agent 的含义

- **不需要构建**：不用 `go build`、`go install` 或任何包管理器。
- **不需要检查运行时依赖**：没有动态库、解释器或环境变量要求。
- **跨平台命令一致**：除 Windows 可执行文件名带 `.exe` 外，子命令与选项在各平台相同。
- **可直接放到任意目录**：单文件，无安装路径要求；加入 `PATH` 后可直接用 `gsbox` 调用。
- **启动检查固定**：`gsbox -h` 即可确认二进制可运行，无需额外探测步骤。

## 注意

- 下载来源应为官方 Releases；不要假设系统包管理器里有 gsbox。
- 若无网络下载条件，才考虑从源码构建（需要 Go 工具链），但这属于例外路径。
- 平台覆盖以 Releases 页面为准（Windows / Linux / macOS 等）。
