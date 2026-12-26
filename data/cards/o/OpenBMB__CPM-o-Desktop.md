# OpenBMB/CPM-o-Desktop

⭐ 81 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OpenBMB/CPM-o-Desktop) · [官网](https://openbmb.cn/en/application/cpm-o-desktop) · 组织维护 · 中文 README

**给 MiniCPM-o 5.5 等全双工多模态模型提供桌面端 Agent 运行环境**

CPM-o Desktop 是面向 MiniCPM-o 5.5 的开源 Agent harness，包含本地运行时与桌面客户端。架构上以异步消息总线分离前台实时对话（听/说、可被打断）与后台任务执行（拆解步骤、调用工具、委派子 Agent）。开发者可接入自有模型端点、通过插件与 MCP 添加工具、管理任务、记忆检索与权限控制。支持 MiniCPM-o、GPT-Live、MOSS Live、Gemini Live、Qwen-Omni Realtime 等语音模型协议适配。桌面构建可从 Releases 下载，也可用 Node.js + pnpm 从源码运行 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步消息总线分离前台实时对话与后台任务执行，支持打断与追问
- 语音模型适配层统一 MiniCPM-o、GPT-Live、MOSS Live、Gemini Live、Qwen-Omni Realtime 协议
- 通过 Cordva 插件、MCP 服务器与运行时注册工具添加能力
- SQLite 关键词与向量检索的记忆层，权限审批与请求全链路诊断

## 适用场景

- 搭建可语音打断、边聊边执行多步任务的桌面全双工助手
- 接入自部署模型端点并挂载 MCP/插件工具做 Agent 开发调试
- 配合 Codex、Claude Code 等 CLI Agent 在本地工作区执行编码任务
- 桌面端展示对话、任务进度与工具调用便于排查请求链路

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: **CPM-o Desktop** is an open-source agent harness for MiniCPM-o 5.5. It includes a local runtime and a desktop clie
> L19: Developers can connect their own model endpoints, add tools through plugins and MCP, and use the built-in task mana
> L70: The foreground adapter translates each provider's protocol into the same internal events. Switch voice models for t

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/CPM-o-Desktop 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 87
    line [17, 42, 81]
```

2026-12-24 17 → 2026-12-26 81（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `0a5876ad8aca` · [字段定义](../../DATASET.md)*
