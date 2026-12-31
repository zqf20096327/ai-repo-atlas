# lilhammerfun/swartz

⭐ 11 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/lilhammerfun/swartz) · [官网](https://openswartz.dev/) · 个人维护 · 中文 README

**面向学习者的 AI 学习平台：分支对话与私有教科书**

以公益为定位的 AI 学习平台，将学习内容按主题组织为项目工作区。核心机制包括：从 AI 回答中选取段落进入分支子对话、Markdown 笔记（支持 Excalidraw/Mermaid/KaTeX 及 .md/.docx 导出）、带版本的学习目标与计划、由计划与讨论生成并迭代修订的私有教科书。后端为 Rust + Axum，用 Rig 构建代理并将会话历史存于 PostgreSQL；模型密钥由 BYOK 方式用户提供并加密存储，支持自托管部署，当前无稳定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分支对话：从 AI 回答段落展开子线程追问
- 从学习计划与项目讨论生成可修订的私有教科书
- BYOK 接入自有模型密钥或兼容 HTTPS 网关，密钥服务端加密
- Markdown 笔记支持 Excalidraw/Mermaid/KaTeX 与 .md/.docx 导出

## 适用场景

- 从实际问题出发沿追问链进入学科知识学习
- 把问题、笔记与讲解沉淀为可回访的私人教科书
- 按项目管理某一学科的学习目标、计划与进度

## 场景标签

`知识库管理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: OpenSwartz is an AI learning platform built for the public good. Our mission is to give everyone the opportunity to 
> L24: In OpenSwartz, you can start with the work orders. Draw a line from each technician to every job they can do. Ask w
> L36: - **Evolving private textbooks**: Generate and revise a private textbook from your learning plan and project discus

## 星数曲线

```mermaid
xychart-beta
    title "lilhammerfun/swartz 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-27 10 → 2026-12-31 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2b70d91fc21d` · [字段定义](../../DATASET.md)*
