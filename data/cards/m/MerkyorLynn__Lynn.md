# MerkyorLynn/Lynn

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/MerkyorLynn/Lynn) · [官网](https://download.merkyorlynn.com/download.html) · 个人维护 · 中文 README

**给个人用户的开源桌面 AI 助手与 CLI，提供对话、任务执行与本地模型运行**

同时提供 Electron 桌面 GUI 与独立 CLI 的开源 AI Agent：以对话完成搜索、文件处理、代码任务与实时语音。默认模型 Step 5 Preview 由 Brain 路由托管，本地可安装 llama.cpp GGUF 格式的 Qwen3.8-27B Coder390（Q2/Q3 两档，按显存推荐并做 SHA-256 校验）。CLI 可输出 JSON/JSONL，作为 Codex/Claude 等工具的无头 worker，支持 MCP、会话搜索与手机续聊。安装为一行 npm 命令或桌面安装包，本地模型对显存/统一内存有明确容量门槛。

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

- 桌面 GUI 与 CLI 共享模型与工具能力，CLI 可作为其他 Agent/CI 的无头 worker
- 本地模型 Coder390 Q2/Q3 按 16GB/24GB 显存分档，内置 Q4 MTP，SHA-256 校验
- 实时语音对话（StepAudio 2.5 Realtime）与长期记忆
- 一个 --agent 把任务派给 Codex/Claude Code/Qwen/Kimi 等，统一输出 Fleet JSONL

## 适用场景

- 用对话完成搜索、文件处理、编码等日常任务
- 在终端把 Lynn 作为其他 Agent 或 CI 的无头 worker
- 在满足显存条件的设备上本地运行代码模型
- 通过 MCP 扫码接入 Kimi 数据源与实时语音对话

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  开源桌面 AI 助手 · 聊天与任务进度一目了然 · 实时语音 · 长期记忆
> L22: Lynn 是同时提供桌面 GUI 与独立 CLI 的开源 AI Agent：用对话完成搜索、文件处理、代码任务和实时语音，也可以作为其他 Agent 或 CI 的无头 worker。**当前 GUI / CLI 均为 V0.87.
> L79: 桌面端管理对话、文件、任务进度与改动确认；CLI 提供终端交互、代码任务和无头 worker。两者共享默认模型与工具执行能力。CLI 可输出机器可读的 JSON / JSONL，供终端、CI 或其他 Agent 调用，无需把桌面窗

## 星数曲线

```mermaid
xychart-beta
    title "MerkyorLynn/Lynn 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-29"]
    y-axis "stars" 61 --> 74
    line [64, 65, 62, 68, 69, 70, 71, 72, 73, 73]
```

2026-10-27 64 → 2026-11-29 73（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `93efd6a2f165` · [字段定义](../../DATASET.md)*
