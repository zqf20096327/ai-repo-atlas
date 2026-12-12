# rulith-dev/rulith-inference

⭐ 63 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rulith-dev/rulith-inference) · 个人维护 · 中文 README

**在单台 AMD Strix Halo Windows 机器上本地运行 125B MoE 模型的桌面应用**

由打补丁的 llama.cpp（针对 gfx1151 与目标模型改动 181 个文件）、管理器与桌面应用组成的本地推理方案：应用自带运行时，从 Hugging Face 下载模型并校验 SHA-256，在本地 8080 端口提供 OpenAI Chat Completions/Responses 与 Anthropic Messages 兼容 API，支持流式、工具调用、MTP 投机解码、八会话并发槽位与图像输入；另含 Rulith Brain 长期记忆页（独立许可、30 天试用）。限制为仅 Windows 11 与 Radeon 8060S。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地服务器暴露 OpenAI/Anthropic 兼容 API（127.0.0.1:8080/v1），含流式与工具调用
- 针对 gfx1151 的专家内核、EXL3 权重流式与 MTP 投机解码
- 八会话槽位复用与 prompt 缓存（GPU 复制、磁盘持久化）
- 模型文件 SHA-256 校验，可复用已有 LM Studio 文件夹

## 适用场景

- 在 Ryzen AI Max+ 395 上离线运行 Qwen4-35B-A3B 等大模型
- 把本地模型接入 Codex、Claude Code 等编码 agent
- 本地多会话 agent 场景下共享长 system prompt
- 本地文档问答（配合 Rulith Brain 长期记忆）

## 场景标签

`Agent 记忆` `编码 Agent` `文档问答` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L5: Rulith Inference is a desktop app and a local server for **Qwen4-35B-A3B** and **Qwen3.8-Flash-Next** (125B paramete
> L7: app downloads the model itself and serves it to its own chat window and to any OpenAI- or Anthropic-compatible
> L8: client, coding agents included. Underneath is llama.cpp with 181 files changed for this GPU and this model.

## 星数曲线

```mermaid
xychart-beta
    title "rulith-dev/rulith-inference 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 52 --> 64
    line [53, 54, 55, 56, 57, 59, 60, 61, 62, 63, 63]
```

2026-11-13 53 → 2026-12-12 63（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `09930dfe4795` · [字段定义](../../DATASET.md)*
