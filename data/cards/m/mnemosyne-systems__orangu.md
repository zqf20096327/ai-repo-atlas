# mnemosyne-systems/orangu

⭐ 60 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 组织维护

**面向开发者的本地离线终端 AI 编码全栈（Rust 实现）**

一套用 Rust 端到端实现的本地 AI 编码环境，包含终端编码界面、按需模型代理（coordinator）和纯 Rust GGUF 推理引擎三层，层间以 OpenAI 兼容 API 通信。功能覆盖交互式与 LLM 驱动的代码评审、补丁生成、MCP 工具集成、子代理、Git 自动化、Tree-sitter 代码知识图谱与语义检索，并支持文本、图像、视频、语音模型的本地服务。下载模型后无需联网、零遥测，面向希望在本地硬件上运行编码助手的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层全 Rust 栈：终端 CLI、coordinator 代理、GGUF 推理引擎，无 Python/C++ 运行时
- 支持 CPU、Vulkan、Metal、CUDA、ROCm、Rockchip NPU 等硬件加速后端
- 交互式双栏评审 /review 与置信度评分的 LLM 自动评审 /auto_review，/create_patch 生成补丁
- MCP 客户端、子代理/自定义代理（兼容 Claude Code 格式）、跨会话 AGENTS.md 记忆

## 适用场景

- 在终端中对合并基线做交互式与自动化代码评审
- 完全离线环境下让 AI 助手读写本地代码仓库
- 在多台机器上分发运行单个超大模型
- 本地提供 OpenAI/Anthropic 兼容 API 供其他客户端调用

## 场景标签

`编码 Agent` `代码审查` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L7: **A complete, self-contained AI coding stack:** It ships all three layers, written end-to-end in Rust:
> L10: 3. **`orangu-server`** - Native, pure-Rust GGUF inference engine (**no llama.cpp, no ggml, no Python**).

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-21"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 60, 60]
```

2026-11-22 59 → 2026-12-21 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e03dc6749bf7` · [字段定义](../../DATASET.md)*
