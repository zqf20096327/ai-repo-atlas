# MerkyorLynn/Lynn

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/MerkyorLynn/Lynn) · [官网](https://download.merkyorlynn.com/download.html) · 个人维护 · 中文 README

**开源桌面 AI Agent 与 CLI：对话完成任务并支持本地模型运行**

同时提供 Electron 桌面 GUI 与独立 CLI 的开源 AI Agent：通过对话完成搜索、文件处理、代码任务与实时语音，CLI 可输出 JSON/JSONL 作为其他 Agent 或 CI 的无头 worker。默认模型为 Step 5 Preview（Brain 路由），支持绑定 OpenAI 兼容端点，并提供基于 llama.cpp GGUF 的本地模型 Coder390 Q2/Q3 档位，按显存/统一内存分档校验安装。CLI 经 npm 一行命令安装，Linux 提供 Debian 包与 AppImage。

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

- GUI 与 CLI 共享模型与工具执行，CLI 支持 --json/JSONL 无头调用
- 本地 llama.cpp GGUF 模型 Q2/Q3 分档，按显存/统一内存校验安装门槛
- 可派发任务给 Codex / Claude Code / Qwen / Kimi 等 worker 并统一输出 Fleet JSONL
- 实时语音（StepAudio 2.5 Realtime）与长期记忆、会话管理

## 适用场景

- 桌面端通过对话处理文件、代码与搜索任务
- 把 CLI 作为后台 worker 供其他 Agent 或 CI 调用
- 在满足显存条件的本机运行 GGUF 代码模型
- 多 Agent 协作时统一安全边界与 JSONL 输出

## 场景标签

`AI 助手` `语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: Lynn 是同时提供桌面 GUI 与独立 CLI 的开源 AI Agent：用对话完成搜索、文件处理、代码任务和实时语音，也可以作为其他 Agent 或 CI 的无头 worker。**当前 GUI / CLI 均为 V0.87.
> L33: |本地文本与代码任务|**Qwen3.8-27B Coder390 EfficientThink**|设置中明确选择、安装、启动 llama.cpp Q2 / Q3|
> L85: Lynn CLI 提供终端 TUI、Markdown 渲染、流式输出、工具调用和长任务续跑，既可交互使用，也可作为其他智能体和 CI 的无头 worker。**一行命令安装 V0.87.7，不用克隆仓库或自行编译。**

## 星数曲线

```mermaid
xychart-beta
    title "MerkyorLynn/Lynn 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-17"]
    y-axis "stars" 71 --> 74
    line [72, 73, 73]
```

2026-11-18 72 → 2026-12-17 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dadd846674d9` · [字段定义](../../DATASET.md)*
