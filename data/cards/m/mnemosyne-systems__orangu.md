# mnemosyne-systems/orangu

⭐ 60 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 组织维护

**本地离线的终端 AI 编码环境：终端里完成编码、审查与推理**

用 Rust 端到端实现的三层本地 AI 编码栈：终端编码环境（orangu）、模型管理与服务器代理（orangu-coordinator）、纯 Rust GGUF 推理引擎（orangu-server）。支持交互式与 LLM 驱动的代码审查、补丁生成、Git 自动化、MCP 工具接入、子代理、Tree-sitter 知识图谱与语义检索；模型下载后可完全离线运行。通过脚本安装到 Linux/macOS/Windows，服务器层支持多种 GPU 后端加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 三层栈：CLI、协调器与自研 GGUF 推理引擎
- 本地运行，零遥测，模型下载后无需联网
- /review、/auto_review、/create_patch 代码审查闭环
- 推理服务器提供 OpenAI 与 Anthropic 兼容 API，支持文本/图像/视频/语音模型

## 适用场景

- 在终端中对本地模型进行编码辅助与代码审查
- 无网络环境下私有化运行 AI 编码工作流
- 在多台机器间分发大模型的推理负载
- 对接 MCP 服务器扩展工具能力

## 场景标签

`代码审查` `推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L10: 3. **`orangu-server`** - Native, pure-Rust GGUF inference engine (**no llama.cpp, no ggml, no Python**).
> L22: - **Subagents & Custom Agents** - Delegate exploration, tests, docs, web research and SSH file transfers to subagen

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-23"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 60, 60]
```

2026-11-24 59 → 2026-12-23 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3bed11fd2c3a` · [字段定义](../../DATASET.md)*
