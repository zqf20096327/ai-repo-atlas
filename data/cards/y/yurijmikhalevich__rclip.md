# yurijmikhalevich/rclip

⭐ 1,113 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图片搜索工具：用自然语言或示例图搜本地文件夹**

rclip 是一个命令行图片搜索工具，对本目录及子目录的图片建立索引，支持自然语言查询、以图搜图及多查询加减权重组合。模型在本地运行，索引保留在本机，不需要导入照片库或上传文件。结果可输出 JSON 供脚本与 AI agent 调用，可管道到 xargs/feh 等 Unix 工具；提供交互式终端 UI（需 Kitty 图形协议终端）。安装覆盖 Linux 各发行版包管理器、macOS（仅 Apple Silicon）、Windows。首次索引耗时随图片量与硬件而定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言查询、以图搜图及文本/图像查询组合加减与权重
- 本地运行、索引不离开本机，可经 SSH 在无头服务器使用
- --json 输出供脚本与 AI agent 调用，提供 Agent Skills 安装
- 提供 apt/dnf/zypper/brew/scoop/Snap/Cargo/PyPI 等多种安装途径

## 适用场景

- 在本地照片文件夹里按内容描述直接搜索，不导入照片库
- 在 NAS 或服务器上通过 SSH 搜索图片
- 把搜索结果管道给 xargs/feh 等工具做批量处理
- 让 AI agent 通过 --json 调用图片搜索能力

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L25: - **Nothing leaves your machine.** Unlike cloud photo search, the model runs locally and the index stays on your co
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1060 --> 1117
    line [1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1089, 1091, 1092, 1098, 1104, 1113]
```

2026-11-23 1,064 → 2026-12-22 1,113（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `47a75a2524ce` · [字段定义](../../DATASET.md)*
