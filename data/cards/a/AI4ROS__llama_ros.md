# AI4ROS/llama_ros

⭐ 269 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AI4ROS/llama_ros) · [官网](https://ai4ros.github.io/llama_ros/) · 组织维护

**在 ROS 2 中集成 llama.cpp 以运行 GGUF 模型**

提供一组 ROS 2 软件包，将 llama.cpp 接入 ROS 2 项目，支持运行 GGUF 格式的 LLM、VLM、音频语言、嵌入与重排序模型。提供 OpenAI 兼容的 chat completions 接口，包含工具调用、推理与流式输出，并支持投机解码、GBNF 语法和运行时修改 LoRA。支持 Humble 到 Lyrical 多个 ROS 2 发行版，可从源码构建或使用 Docker，构建时可选择 CUDA、Metal 或 CPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 ROS 2 包形式运行 GGUF 格式的 LLM/VLM/音频/嵌入/重排序模型
- 提供 OpenAI 兼容的 chat completions 接口，支持工具调用、推理与流式输出
- 支持 GBNF 语法与运行时修改 LoRA
- 覆盖 Humble/Iron/Jazzy/Kilted/Lyrical 五个 ROS 2 发行版

## 适用场景

- 在 ROS 2 机器人项目中本地运行 GGUF 大语言模型
- 通过 ROS 2 接口进行文本生成、嵌入与重排序
- 构建基于 whisper_ros 与 llama_ros 的语音聊天机器人
- 用 LangChain 在 ROS 2 中做 RAG 与 agent 示例

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: This repository provides a set of ROS 2 packages to integrate llama.cpp into ROS 2. Using the llama_ros packages, yo
> L7: |ROS 2 Distro|Branch|Build status|Docker Image|

## 星数曲线

```mermaid
xychart-beta
    title "AI4ROS/llama_ros 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 266 --> 270
    line [268, 267, 268, 269, 269]
```

2026-12-12 268 → 2026-12-30 269（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `41d7301d1874` · [字段定义](../../DATASET.md)*
