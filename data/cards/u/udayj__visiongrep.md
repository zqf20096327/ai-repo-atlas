# udayj/visiongrep

⭐ 27 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/udayj/visiongrep) · 个人维护

**给编码 Agent 用的本地 CLIP 语义图片搜索 CLI**

Rust 编写的单二进制命令行工具，用 CLIP 模型按内容搜图片：支持文本描述、示例图片或两者组合查询，输出纯文本/JSON/NUL 分隔路径，可与 jq、xargs、fd、git ls-files 等管道衔接。模型在本地运行（约 375 MB，首次下载），之后离线可用；嵌入结果存 SQLite 索引，支持断点续索引和 contact-sheet 预览图。定位为主要供 Claude Code、Codex 等编码 Agent 通过 shell 调用，附带 SKILL.md 安装说明；不支持打标、移动、编辑图片，也不调用语言模型。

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

- 文本/图片/组合三种查询方式，结果输出 JSON 与编号 contact-sheet PNG
- 本地 CLIP 模型（DataComp 视觉模型 INT8 量化），下载后离线运行
- 嵌入索引存 .visiongrep.db，支持中断续跑与增量索引
- SKILL.md 与 AGENTS.md 片段供 Agent 集成调用

## 适用场景

- 让编码 Agent 在大图库里按描述找封面图或素材
- 用现有图片做 mood board 找更多相似图
- 本地离线对几千张照片做语义检索并管道接 xargs/jq 处理

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: visiongrep searches a folder of images by what is in them. You describe what you want, show it
> L10: It is written mainly for coding agents such as Claude Code and Codex, though it works just as
> L20: The CLIP models run on your machine. They are downloaded once, about 375 MB, and after that

## 星数曲线

```mermaid
xychart-beta
    title "udayj/visiongrep 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 28
    line [21, 24, 27]
```

2026-12-30 21 → 2027-01-01 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `da1fa2109ac4` · [字段定义](../../DATASET.md)*
