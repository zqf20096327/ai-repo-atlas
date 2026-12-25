# OpenBMB/CPM-o-Desktop

⭐ 42 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OpenBMB/CPM-o-Desktop) · [官网](https://openbmb.cn/en/application/cpm-o-desktop) · 组织维护 · 中文 README

**面向 MiniCPM-o 5.5 等全双工全模态模型的桌面 Agent 运行时**

包含本地运行时与桌面客户端（Tauri）两部分：前台以语音/视频/文本全双工对话，后台任务模型拆解步骤、调用工具并委派给本地子代理，异步消息总线在两者间传递请求、进度与语音摘要。开发者可接入自定义模型端点、通过插件与 MCP 添加工具、使用内置任务管理、记忆检索与权限控制，并可在界面中从输入到回复逐步追踪调试。语音会话随连接断开而结束；语音识别、唤醒词与声纹默认本地处理，托管转写需另行开启。提供安装包下载与源码运行两种方式。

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

- 前台全双工对话与后台任务执行分离的异步消息总线架构
- 语音模型适配层统一 MiniCPM-o/GPT-Live/MOSS Live/Gemini Live/Qwen-Omni Realtime 协议
- 支持 Cordis 插件、MCP 服务器与运行时注册工具，启用前可审查
- 可经 ACP 连接 Codex、Claude Code 等 CLI 代理作为本地子代理

## 适用场景

- 用语音边对话边委派多步任务，任务执行中可打断或追加指令
- 共享摄像头/屏幕给模型做实时视频理解
- 接入自建模型端点与自有工具，构建可追踪调试的语音代理工作台

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L17: **CPM-o Desktop** is an open-source agent harness for MiniCPM-o 5.5. It includes a local runtime and a desktop clie
> L19: Developers can connect their own model endpoints, add tools through plugins and MCP, and use the built-in task mana
> L70: The foreground adapter translates each provider's protocol into the same internal events. Switch voice models for t

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/CPM-o-Desktop 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 44
    line [17, 42]
```

2026-12-24 17 → 2026-12-25 42（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5c1140ac9301` · [字段定义](../../DATASET.md)*
