# turing-draw/turing

⭐ 5 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/turing-draw/turing) · [官网](https://turing.cztcode.com/) · 个人维护 · 中文 README

**把 AI agent 的代码解释转为分步手绘 Excalidraw 图的 CLI**

Turing 接收 AI agent（OpenClaw、Codex、Claude Code 等）对代码库、协议、论文或工作流的讲解，将其渲染为交互式手绘 Excalidraw 画布并配逐步讲解卡片，支持键盘导航步骤、自动聚焦镜头与 node:/term: 内链跳转。核心机制包括分组 ELK 层级布局（dagre 回退）、正交边重路由与标签避让；agent 通过 turing guide/validate/draw 命令生成并校验 Lesson DSL JSON。默认本地运行（127.0.0.1，数据存 ~/.turing/），可选部署到 Cloudflare Worker 做公开直播。需 Node.js 22+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多图叙事：模块总览图与流程细节图切换，键盘逐步导航
- 确定性手绘布局：ELK 层级布局 + dagre 回退 + 标签避让 + 镜头聚焦
- turing validate --strict 在渲染前校验字段、链接与行宽预算
- 本地优先（SSE、零账号），可选 Cloudflare Worker 公开分享

## 适用场景

- 让 AI agent 讲解陌生代码库时生成分步可视化图
- 为协议、论文或工作流制作带旁白的教学图
- 通过 Cloudflare 部署分享实时讲解直播

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L24: Turing turns an AI agent's explanation of a codebase, protocol, paper, or workflow into an interactive, hand-drawn 
> L38: The agent drafts the diagram JSON, checks schema/layout quality with `turing validate --strict`, starts a local pre

## 星数曲线

```mermaid
xychart-beta
    title "turing-draw/turing 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-17 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `da6f24ebf5b9` · [字段定义](../../DATASET.md)*
