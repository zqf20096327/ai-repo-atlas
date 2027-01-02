# dramaclaw/dramaclaw

⭐ 5,255 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/dramaclaw/dramaclaw) · [官网](https://dramaclaw.ai) · 组织维护 · 中文 README

**自托管的 AIGC 视频生产线：从剧本到成片一条流水线**

DramaClaw 是可自托管的 AI 短剧/视频生产引擎，包含三个核心模块：Xia Director 内置 agent（自然语言简报生成并执行画布工作流）、XiaHua 无限画布（图像/视频/音频/3D/交互故事节点化生成与编辑）、Series 流水线（从小说或剧本结构化解析、分集规划、分镜、配音到成片导出）。模型经 OpenAI 兼容网关接入或本机运行，素材保留在本地。Docker Compose 部署，无需 GPU、数据库或消息队列，本地开发需 Python 3.11-3.12、uv、Node/pnpm 与 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Xia Director agent：自然语言简报→画布工作流→生成资产→合成视频
- 无限画布支持图像、视频、音频、3D 全景、交互故事与网页节点，各节点保留生成历史
- Series 流水线：剧本结构化解析、分镜、情感感知配音、成片与字幕导出
- 经 OpenAI 兼容网关接入任意模型，亦通过 MCP 向 Codex/Claude Code 等外部 agent 暴露工作流

## 适用场景

- 从一部小说或剧本批量生产短剧成片
- 电商广告与 IP 角色广告的视频内容制作
- 制作带分支选择与多结局的交互式故事
- 在画布上生成与编辑图像、视频、配音等资产

## 场景标签

`工作流自动化` `视频生成` `语音合成` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L61: DramaClaw is a **self-hostable production line for AI drama**: from manuscript to finished episodes, and from a one
> L63: - **Xia Director** — the built-in agent. Describe what you want; it plans the workflow, lays out the nodes and runs
> L65: - **Series (XiaJi)** — the pipeline. Drop in a novel or screenplay; DramaClaw structures the story, writes scripts,
> L67: Bring any model through an OpenAI-compatible gateway, run it on your own machine, and keep your material.

## 星数曲线

```mermaid
xychart-beta
    title "dramaclaw/dramaclaw 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4979 --> 7491
    line [7282, 7197, 7207, 6637, 6642, 6652, 6662, 6543, 6542, 6550, 6552, 6073, 6080, 5584, 5586, 5548, 5552, 5560, 5572, 5576, 5188, 5194, 5199, 5204, 5227, 5255, 5255]
```

2026-12-03 7,282 → 2027-01-02 5,255（-2,027）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5622d3e044a9` · [字段定义](../../DATASET.md)*
