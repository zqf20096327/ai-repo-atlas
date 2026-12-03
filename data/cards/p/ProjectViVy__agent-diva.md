# ProjectViVy/agent-diva

⭐ 68 · Vue · 推送 2026-11-10 · [GitHub](https://github.com/ProjectViVy/agent-diva) · [官网](https://projectvivy.github.io/agent-diva-docs/) · 组织维护 · 中文 README

**Windows 桌面 AI 助手：本地会话与工具工作区**

基于 Tauri 与 Vue 的 Windows x64 桌面 AI 助手，运行独立构建的 Diva Rust 核心，提供流式对话、本地持久化会话，以及工具、技能与 persona 的工作区。启动时选择 provider 并填入 API key，支持 OpenAI/Anthropic 兼容端点编辑与默认模型选择；可初始化 Python 工作区、连接 MCP 服务器、管理本地技能与六份核心 persona 文件。提供 Windows NSIS 按用户安装包，也可从源码构建。项目自述完整发布验收仍在进行中，部分场景尚待验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式对话、工具调用检查、会话保存与重开
- OpenAI/Anthropic 兼容端点，API key 只写存储
- MCP 服务器连接与受限制 OS 环境的 Python 工作区
- 托盘驻留、崩溃恢复与升级/卸载后数据保留

## 适用场景

- 在 Windows 桌面使用本地持久会话的 AI 助手
- 通过自选 API 端点与模型运行个人助手
- 管理本地技能、MCP 连接与自定义 persona

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Agent Diva is a Windows x64 desktop AI assistant from Project ViVy. Its Tauri and Vue app runs an independently buil
> L14: 2. On first launch, choose a provider, enter its API key or environment-variable reference, and save. Continue afte

## 星数曲线

```mermaid
xychart-beta
    title "ProjectViVy/agent-diva 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-21", "2026-12-03"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-10-31 66 → 2026-12-03 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `65edfbb82382` · [字段定义](../../DATASET.md)*
