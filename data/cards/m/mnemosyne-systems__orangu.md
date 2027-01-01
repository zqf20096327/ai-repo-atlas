# mnemosyne-systems/orangu

⭐ 61 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/mnemosyne-systems/orangu) · [官网](https://mnemosyne-systems.github.io/orangu/) · 组织维护

**终端内的本地离线 AI 编码环境：自带 Rust 推理引擎全栈**

面向开发者的终端编码环境，由三层纯 Rust 组件组成：终端 UI（代码审查、Git 工具、知识图谱）、按需启停模型服务器的协调器、以及原生 GGUF 推理引擎。下载模型后可完全离线运行，无遥测。核心机制包括交互式双栏 diff 审查（/review）、LLM 置信度评分自动审查（/auto_review）、审查结论转补丁（/create_patch）、MCP 工具集成、子代理后台任务，以及跨机器模型分片路由。推理引擎支持 27 个模型家族与多种硬件加速后端。安装通过 curl 脚本进行，SHA256 校验与签名验证。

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

- 三层纯 Rust 全栈：终端 UI、协调器代理、原生 GGUF 推理引擎（无 llama.cpp/ggml/Python）
- 代码审查工作流：双栏交互审查、置信度评分自动审查、审查发现生成补丁
- 推理引擎覆盖文本、图像、视频、语音生成与语音识别，提供 OpenAI/Anthropic 兼容 API
- MCP 客户端、SKILL.md 技能发现、Claude Code 格式自定义代理与 AGENTS.md 跨会话记忆

## 适用场景

- 在终端内对本地仓库做 AI 辅助代码审查与补丁生成
- 无网络环境下运行本地模型进行编码与多模态推理
- 多台机器分担单卡装不下的大模型推理
- 用 Tree-sitter 知识图谱和语义检索理解代码库

## 场景标签

`编码 Agent` `代码审查` `推理引擎` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L3: **orangu** is a local, workspace-aware, tool-driven coding environment for your terminal.
> L104: |**`orangu-server`**|Native GGUF inference engine (CPU, Vulkan, Metal, DX12, CUDA, OpenCL, ROCm, Rockchip NPU), Op
> L122: A high-performance inference engine built entirely in Rust:

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-systems/orangu 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-01"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-03 60 → 2027-01-01 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4c492d14d72f` · [字段定义](../../DATASET.md)*
