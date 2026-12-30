# mnemosyne-systems/orangu

⭐ 61 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 个人维护

**本地离线的终端 AI 编程环境：CLI+模型管理+纯 Rust 推理引擎**

面向开发者的终端编码环境，由三层组成：终端 CLI（代码评审、Git 工具、知识图谱）、按需启停模型服务器的协调器、以及纯 Rust 实现的 GGUF 推理引擎，不依赖 llama.cpp 或 Python。各层通过 OpenAI 兼容 API 通信，另提供 /v1/messages 的 Anthropic API。下载服务器与模型后可完全离线运行，无遥测。通过 shell 脚本安装到本地 bin 目录，交互式向导完成配置，支持 CPU 与 Vulkan/Metal/CUDA 等多种加速后端。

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

- 端到端纯 Rust 技术栈：CLI、协调器、GGUF 推理引擎，无 Python/C++ 运行时
- 100% 本地离线运行，零遥测，代码与提示不出本机
- 支持 27 个模型家族的文本/图像/视频/语音服务与多种量化格式
- 双模式代码评审：交互式 diff 评审与带置信度评分的 LLM 自动评审，可生成补丁

## 适用场景

- 在终端内对本地代码库做 AI 辅助评审与补丁生成
- 内网/离线环境下运行编码助手，代码不出本机
- 跨多台机器分摊过大模型的推理负载
- 用本地嵌入与 Tree-sitter 符号图做语义代码检索

## 场景标签

`代码审查` `知识图谱` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L10: 3. **`orangu-server`** - Native, pure-Rust GGUF inference engine (**no llama.cpp, no ggml, no Python**).
> L123: - **Broad Architecture Coverage**: Runs 27 servable model families, including Llama, Mistral (3 and Large 4), Qwen

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-27", "2026-12-30"]
    y-axis "stars" 59 --> 62
    line [61, 60, 61, 61]
```

2026-12-01 61 → 2026-12-30 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `20dbc7d7f857` · [字段定义](../../DATASET.md)*
