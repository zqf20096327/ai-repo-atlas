# yw0nam/YUI

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/yw0nam/YUI) · [官网](https://yw0nam.github.io/YUI/) · 个人维护 · 中文 README

**把已有 AI agent 变成桌面 VRM 伴侣的桌面应用**

YUI 本身不含模型，定位为桌面 VRM 形象层：它感知消息、空闲、窗口切换等事件并转发给你已运行的 agent（OpenClaw、Hermes Agent 或任何 Chat Completions 端点），由后者决定说什么，YUI 负责表情、口型、动作与语音呈现。支持最多四个角色共享桌面、插件/技能扩展、TTS 与语音识别配置、主动搭话频率控制。无遥测，本地明文存储密钥；仅支持 Apple Silicon Mac 与 Windows x64，采用 PolyForm Noncommercial 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明置顶的 VRM 桌面形象：走动、爬窗沿、被抛落时落地
- 通过 WebSocket 接入 OpenClaw/Hermes Agent，或手填任意 OpenAI 兼容端点
- 每条回复由 brain 选择表情、手势与语调，口型随语音同步
- 插件/技能扩展与最多四角色共享一次对话

## 适用场景

- 给已在运行的 agent 一个桌面形象与语音交互
- 同时与多个 VRM 角色对话并让它们互相转达消息
- 让 agent 主动汇报后台任务进展并配合表情动作

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L22: YUI connects to two kinds of backend: an agent over the `websocket` protocol (OpenClaw or Hermes Agent), or any ser
> L80: YUI is the body, and the model or agent you connect is the brain. YUI notices what happens, such as a message from 
> L82: YUI ships no model of its own, so pick the brain by what it can do. Her settings, your Threads, terminals and plugi

## 星数曲线

```mermaid
xychart-beta
    title "yw0nam/YUI 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 26, 27, 28, 29, 30]
```

2026-11-21 21 → 2026-12-20 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `89ab113e2b14` · [字段定义](../../DATASET.md)*
