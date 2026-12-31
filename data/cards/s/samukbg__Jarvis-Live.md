# samukbg/Jarvis-Live

⭐ 23 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/samukbg/Jarvis-Live) · [官网](https://jarvis-live.xyz) · 个人维护

**自托管实时语音 AI 助手，带照片级虚拟形象并委托编码 Agent 干活**

基于 Node.js/Express 与 React 的自托管语音助手：通过 Gemini Live（或 OpenAI Realtime、本地 LFM3-Audio/llama.cpp）实现全双工语音对话，支持打断、唤醒词与对话记忆；照片级 AVTR-1 虚拟形象以 25 fps 渲染并经 WebRTC 推流，口型同步。核心机制是 Agent 编排：自动检测本机已装的 Claude Code、Codex、Antigravity、Hermes 等 CLI，用快路径或 LLM 规划器路由任务、流式汇报并朗读结果。限制：完整体验需 Gemini API key，虚拟形象需 NVIDIA GPU，移动应用不包含在本仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工语音对话：支持打断（barge-in）与本地唤醒词
- 自动检测本机编码 Agent CLI 并编排委派，支持多 Agent 并行
- AVTR-1 照片级虚拟形象，可用单张照片自建并克隆语音（XTTS）
- 本地优先：Ollama 集群负载均衡，无账号无遥测

## 适用场景

- 在自己的电脑上用语音指挥 AI 完成代码重构、文件编辑等实际任务
- 需要私有部署、数据不出本机的语音助手
- 带虚拟形象与语音问答的家庭/桌面 AI 终端
- 通过 iPhone/Apple Watch 远程访问家中的助手服务器

## 场景标签

`语音 Agent` `AI 助手` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Talk to your computer the way Tony Stark does.** You speak, Jarvis answers out loud in real time, a photoreal ava
> L35: - 🛠️ **It actually does things.** Jarvis orchestrates real coding agents (**Claude Code, OpenAI Codex, Google Antig
> L62: Jarvis **auto-detects** which agent CLIs are installed, lists their models, routes each request with a fast-path (s

## 星数曲线

```mermaid
xychart-beta
    title "samukbg/Jarvis-Live 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 24
    line [12, 14, 15, 16, 18, 19, 21, 22, 23, 23]
```

2026-12-02 12 → 2026-12-31 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8139d53a1dd2` · [字段定义](../../DATASET.md)*
