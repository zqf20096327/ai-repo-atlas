# MerkyorLynn/Lynn

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MerkyorLynn/Lynn) · [官网](https://download.merkyorlynn.com/download.html) · 个人维护 · 中文 README

**开源桌面 AI Agent 与 CLI：对话完成任务并留长期记忆**

同时提供 Electron 桌面 GUI 与独立 CLI 的开源 AI Agent：用对话完成搜索、文件处理、代码任务和实时语音。默认模型为 Step 5 Preview（Brain 路由托管，云端与视觉/语音统一链路），可选本地 Coder390 Q2/Q3 GGUF 模型经 llama.cpp 运行。CLI 可输出 JSON/JSONL 作为其他 Agent（Codex/Claude Code/Qwen/Kimi 等）或 CI 的无头 worker，支持 --best 300 步任务分解、会话压缩、MCP 接入与 BYOK 自定义端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GUI 与 CLI 共享模型与工具能力，CLI 可作无头 worker 输出 JSONL
- 默认 Step 5 Preview 云端路由，可选本地 Coder390 Q2/Q3（llama.cpp GGUF，内置 Q4 MTP）
- 支持 --agent 派发任务给 Codex/Claude Code/Qwen/Kimi 等并统一 Fleet JSONL
- 实时语音（StepAudio 2.5 Realtime）与长任务进度保留、按需回读大结果

## 适用场景

- 在桌面端用对话完成文件、代码与搜索任务并确认改动
- 把 CLI 挂在 CI 或其他 Agent 后面跑自动化代码任务
- 显存 16GB/24GB 的设备本地安装 Q2/Q3 模型离线使用
- 通过 MCP 扫码接入 Kimi 等数据源并多设备续聊

## 场景标签

`AI 助手` `编码 Agent` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: Lynn 是同时提供桌面 GUI 与独立 CLI 的开源 AI Agent：用对话完成搜索、文件处理、代码任务和实时语音，也可以作为其他 Agent 或 CI 的无头 worker。**当前 GUI / CLI 均为 V0.87.
> L75: 桌面端管理对话、文件、任务进度与改动确认；CLI 提供终端交互、代码任务和无头 worker。两者共享默认模型与工具执行能力。CLI 可输出机器可读的 JSON / JSONL，供终端、CI 或其他 Agent 调用，无需把桌面窗
> L88: 默认走 Brain V2 路由:本地 Lynn Brain 可用时优先本地,不可用时自动回到 Lynn 远端 Brain。V0.87.8 的 GUI/CLI 普通对话与任务执行统一使用 **Step 5 Preview (`ste

## 星数曲线

```mermaid
xychart-beta
    title "MerkyorLynn/Lynn 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 71 --> 74
    line [73, 72, 73, 73]
```

2026-12-02 73 → 2026-12-31 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a7cd8cd4ca24` · [字段定义](../../DATASET.md)*
