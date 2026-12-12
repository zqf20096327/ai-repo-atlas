# livekit/agents

⭐ 15,570 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/livekit/agents) · [官网](https://docs.livekit.io/agents) · 组织维护

**给开发者构建实时多模态语音 AI Agent 的框架**

面向服务端部署的实时 Agent 框架，用于构建可看、可听、可理解的多模态对话语音 Agent。核心机制：STT/LLM/TTS 与 Realtime API 可插拔组合、内置任务调度与分发、基于 transformer 的语义轮次检测、原生 MCP 工具接入、pytest 风格内置测试框架。基于 WebRTC 客户端生态，支持电话呼入呼出、终端本地音频测试、热重载开发模式与生产运行模式。Apache-2.0 许可，轮次检测模型另有专门许可。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 60,460 位贡献者
- 涨星:近 1 天 **+26**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:MCP

## 能力要点

- 可混搭 STT、LLM、TTS 与 Realtime API 的插件生态
- 内置任务调度与 dispatch API 连接终端用户
- 原生 MCP 支持，一行代码接入 MCP 服务器工具
- 终端模式本地音频测试、dev 热重载、生产三种运行方式

## 适用场景

- 开发语音对话 Agent 并部署到自有服务器
- 构建可拨打/接听电话的语音 Agent
- 为房间内多用户生成转录
- 搭建带视觉能力的实时 AI 头像应用

## 场景标签

`语音 Agent` `Agent 框架` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L14: The Agent Framework is designed for building realtime, programmable participants
> L20: - **Flexible integrations**: A comprehensive ecosystem to mix and match the right STT, LLM, TTS, and Realtime API t

## 星数曲线

```mermaid
xychart-beta
    title "livekit/agents 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 15180 --> 15593
    line [15214, 15227, 15237, 15249, 15260, 15273, 15284, 15290, 15298, 15306, 15317, 15344, 15355, 15368, 15395, 15407, 15416, 15438, 15458, 15477, 15487, 15493, 15514, 15538, 15559]
```

2026-11-13 15,214 → 2026-12-12 15,559（+345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `4fdd65c7f561` · [字段定义](../../DATASET.md)*
