# 8treenet/goraven

⭐ 855 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/8treenet/goraven) · [官网](https://goraven.dev) · 组织维护 · 中文 README

**面向团队的自托管 AI Agent 工作台，执行任务交付结果**

基于 Go 与 React 的自托管 AI Agent 平台，为团队成员提供隔离的 Agent 工作空间：Agent 读写文件、运行 Shell、调用 MCP 工具链、接入内部 API 与数据库，并经 RAG 实时检索知识库；支持技能市场（提示词/脚本/工作流打包安装）、管理员配额与权限控制、生命周期插件钩子。通过 Docker 单命令部署，数据留在自建服务器，支持接入 OpenAI、Claude、DeepSeek、Qwen、GLM 等兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每成员独立工作空间，共享项目与技能库，管理员控制模型配额与工具权限
- Agent 读写文件、运行 Shell、调用 MCP 工具链与内部 API
- 知识库 RAG 检索，回答带来源
- 生命周期插件钩子（对话前后、工具调用、SSE 事件流）注入自定义逻辑

## 适用场景

- 团队共享部署 Agent，按任务分工并管控模型用量与工具权限
- 让 Agent 读取内部文档与数据库，产出带来源的分析报告
- 将常用提示词与工作流打包为技能，团队一键复用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L6:  Models, tools, knowledge, skills, workflows — all in one runtime. The Agent doesn't just chat. It actually gets wor
> L25: GoRaven gives every person on your team an independent Agent workspace. Not a chat window — a workstation. The Agen
> L53: One Docker command and it's running. Data never leaves your server. Works with OpenAI, Claude, DeepSeek, Qwen, GLM,

## 星数曲线

```mermaid
xychart-beta
    title "8treenet/goraven 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 815 --> 859
    line [819, 822, 827, 830, 833, 836, 818, 846, 847, 849, 852, 854, 855, 856, 854, 855]
```

2026-10-28 819 → 2026-11-30 855（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bcc5f9136c2a` · [字段定义](../../DATASET.md)*
