# mnemosyne-systems/orangu

⭐ 60 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 个人维护

**终端里的本地离线 AI 编码环境：Rust 全栈含推理引擎**

由三个 Rust 组件构成的本地编码环境：终端 CLI（代码审查、Git 工具、知识图谱）、按需启动/停止推理服务并管理模型换入换出的协调器、纯 Rust 的 GGUF 推理引擎（不含 llama.cpp/ggml/Python）。安装脚本下载二进制到 ~/.local/bin，交互式向导写配置；各层通过 OpenAI 兼容 API 通信，同时提供 Anthropic Messages API。支持 MCP、子代理、Claude Code 格式的自定义代理、跨机 worker 分片与多种量化格式。下载模型后完全离线运行，无遥测。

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

- 三层栈（CLI/协调器/推理引擎）端到端纯 Rust 实现，脚本安装二进制
- 支持 26 个模型家族，覆盖文本、图像（Qwen-Image）、视频（LTX-2.5）、TTS（Qwen3-TTS）、语音识别（Whisper）
- 双模式代码审查：交互式双栏 /review 与带 0-100 置信度评分的 /auto_review，/create_patch 生成补丁
- 多机 worker 路由与模型分片；原生 MCP 客户端与 SKILL.md 技能发现

## 适用场景

- 在终端对代码变更做交互式或自动化 AI 审查并生成补丁
- 断网环境下在本地硬件上运行编码代理与多模态模型
- 跨多台机器分摊过大的 GGUF 模型推理
- 通过 MCP 服务器与自定义代理扩展终端工具链

## 场景标签

`代码审查` `编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L7: **A complete, self-contained AI coding stack:** It ships all three layers, written end-to-end in Rust:
> L102: |**`orangu-server`**|Native GGUF inference engine (CPU, Vulkan, Metal, DX12, CUDA, OpenCL, ROCm, Rockchip NPU), Op

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-18"]
    y-axis "stars" 57 --> 62
    line [58, 59, 60, 61, 60, 60]
```

2026-11-19 58 → 2026-12-18 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c0cc91c3e833` · [字段定义](../../DATASET.md)*
