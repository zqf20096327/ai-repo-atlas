# mnemosyne-systems/orangu

⭐ 60 · Rust · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 组织维护

**面向终端开发者的本地离线 AI 编码环境（CLI）**

用 Rust 端到端实现的三层本地编码栈：终端编码环境（代码评审、Git 工具、知识图谱、语义搜索）、按需启停模型服务器的协调代理，以及纯 Rust 的 GGUF 推理引擎（不依赖 llama.cpp/ggml/Python）。提供交互式 /review 与带置信度评分的 /auto_review 两种评审流程、/create_patch 生成补丁，各层通过 OpenAI 兼容 API 通信。下载服务器与模型后可完全离线运行，通过 curl 脚本安装或从源码编译。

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

- 三层 Rust 栈：终端 CLI、模型协调代理、原生 GGUF 推理引擎
- 双模式代码评审：交互式两栏 diff /review 与 LLM 置信度评分 /auto_review
- 支持文本/图像/视频/语音生成端点（Qwen-Image、LTX-2.5、Qwen3-TTS）
- MCP 客户端、SKILL.md 技能发现与 AGENTS.md 跨会话记忆

## 适用场景

- 在无网络环境（air-gapped）中运行 AI 编码助手处理敏感代码
- 在终端内完成 diff 评审并让模型直接生成补丁
- 用本地 GGUF 模型做代码补全、语义搜索与知识图谱分析
- 在单张 GPU 显存约束下自动切换/启停模型服务

## 场景标签

`代码审查` `知识图谱` `语义搜索` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L7: **A complete, self-contained AI coding stack:** It ships all three layers, written end-to-end in Rust:
> L10: 3. **`orangu-server`** - Native, pure-Rust GGUF inference engine (**no llama.cpp, no ggml, no Python**).

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04"]
    y-axis "stars" 49 --> 62
    line [50, 53, 54, 56, 58, 59, 60, 61, 60, 60]
```

2026-11-01 50 → 2026-12-04 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b96adbc208ab` · [字段定义](../../DATASET.md)*
