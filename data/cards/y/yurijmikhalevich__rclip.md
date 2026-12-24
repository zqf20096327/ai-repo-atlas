# yurijmikhalevich/rclip

⭐ 1,116 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**本地离线的终端图像搜索工具：自然语言或示例图找图**

rclip 是一个命令行图像搜索工具，对当前目录及子目录建立本地索引，支持自然语言查询、以图搜图，以及文本与图像查询的加减和权重组合。模型在本地运行，索引保存在本机，不将图片上传；支持通过 SSH 在无头服务器上使用，结果可经 --json 或管道输出给 Unix 工具与脚本。提供交互式终端 UI（需 Kitty 图形协议的终端）。首跑需为目录建索引，后续仅增量索引。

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

- 自然语言查询与以图搜图，可组合加减及权重前缀
- 本地模型与本地索引，不经云端、不需导入图片库
- --json 输出与 -0/-f 管道模式，可接入 xargs、feh 等工具
- 提供 Agent Skill 供 Claude Code 等代理调用

## 适用场景

- 在本地照片文件夹中用自然语言直接搜图
- 通过 SSH 在 NAS 或无头服务器上检索图片
- 在脚本或 AI 代理中以 JSON 方式调用图像搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 
> L153: To teach your AI agent to use rclip, install its skill. In Claude Code:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cc1f8b5c9e83` · [字段定义](../../DATASET.md)*
