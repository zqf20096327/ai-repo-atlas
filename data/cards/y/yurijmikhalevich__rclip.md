# yurijmikhalevich/rclip

⭐ 1,119 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图像搜索工具：自然语言或示例图找图**

命令行图像搜索工具，用 CLIP 类模型对本地文件夹建索引，支持自然语言文本查询、以图搜图，以及文本与图像查询的加减组合和权重前缀。模型与索引均在本地运行，无需上传或导入照片库，可在 SSH/headless 服务器上使用。结果以评分列表、JSON（--json）或交互式 UI（依赖 Kitty 图形协议的终端）输出，可管道接入 xargs、feh 等 Unix 工具。首次运行需索引全部图片，耗时随图片量与硬件而异；后续只索引新增或变更图片。提供 apt/dnf/zypper/brew/scoop/snap/cargo/PyPI 等多渠道安装。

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

- 自然语言、示例图或两者组合（加减与权重前缀）的查询方式
- 模型与索引全本地运行，支持 SSH 与 NAS 场景
- --json 输出供脚本与 AI agent 调用，另提供 Agent Skills 安装
- 交互式 UI 支持网格浏览、预览、复制与下载

## 适用场景

- 在本地照片文件夹中用自然语言找图
- 通过 SSH 在 NAS/无头服务器上检索图片
- 脚本中将搜索结果管道给 xargs/feh 等工具处理
- 让 AI agent 通过 skill 调用图像搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L7: **Runs on your machine. Works over SSH. Pipes into Unix tools.**
> L25: - **Nothing leaves your machine.** Unlike cloud photo search, the model runs locally and the index stays on your co

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1063 --> 1120
    line [1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1089, 1091, 1092, 1098, 1104, 1113, 1116, 1116]
```

2026-11-25 1,067 → 2026-12-24 1,116（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c42978eb86d1` · [字段定义](../../DATASET.md)*
