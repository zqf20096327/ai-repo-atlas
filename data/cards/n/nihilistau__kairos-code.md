# nihilistau/kairos-code

⭐ 3 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nihilistau/kairos-code) · 个人维护

**给开发者：在单张12GB显卡上本地运行Qwen模型的Rust编码agent框架**

一个用Rust编写的coding agent harness，设计目标是在一张12GB VRAM消费级显卡（RTX 2060/3060）上运行本地模型Qwen4-35B-A3B（llama-server）。通过固定小前缀、append-only对话、KV cache复用和子agent轮流使用GPU slot等机制适配低显存。支持TUI交互、headless运行、子agent团队、MCP协议、权限规则（allow/ask/deny）、技能/记忆/笔记本系统，可切换OpenRouter云端profile，并有3D桌面房间界面（Kairos room）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向单张12GB显卡本地运行MoE模型优化：KV cache保持命中、子agent park KV、工具调用修复
- 支持TUI交互、headless运行和子agent团队编排（orchestrator + workers）
- 多profile模型接入：本地llama-server、kairos-code-engine、OpenRouter云模型
- 支持MCP协议、技能/记忆/笔记系统及3D桌面房间界面

## 适用场景

- 在12GB显卡上本地运行coding agent完成代码编写与编辑任务
- 通过子agent团队编排处理多步骤工程任务
- 结合Windows computer use或Blender/Godot扩展agent能力范围

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A coding and agent harness in Rust, built to run on a local model on one consumer GPU. It can also hand work to
> L90: |`qwen4-35b-local` (the default)|Qwen4-35B-A3B (IQ2_S) on llama-server at `127.0.0.1:8080`|a running llama-server (
> L127: |`kc serve`|An HTTP API on `127.0.0.1:7878`, with server-sent events and MCP at `/mcp`, and the Kairos room at `/r
> L129: |`kc mcp`|An MCP server on stdio, so Claude, Kairos or another MCP client can hand kc tasks|

## 星数曲线

```mermaid
xychart-beta
    title "nihilistau/kairos-code 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `158407a60e23` · [字段定义](../../DATASET.md)*
