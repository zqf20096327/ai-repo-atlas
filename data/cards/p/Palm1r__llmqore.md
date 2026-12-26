# Palm1r/llmqore

⭐ 62 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Palm1r/llmqore) · 个人维护 · 中文 README

**给 Qt C++ 开发者的 LLM 接入与 MCP 客户端/服务器库**

Qt/C++ 语言模型接入库，覆盖云端与本地模型调用、MCP 客户端与服务器、ACP 编码代理宿主三种能力，可独立使用。提供统一的 Qt 信号流式回复接口、工具调用（C++ 函数注册、执行前审批）、推理块解析与回放，以及 MCP Bridge 独立命令行工具（多服务器工具聚合、HTTP 与 stdio 互转）。需 C++20 编译器、CMake 3.21+ 与 Qt 5.15/6.5+，通过 FetchContent/Conan/vcpkg 集成；MIT 许可。DeepSeek 与 Qwen 适配已标记废弃且未跑集成测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 provider 客户端类，流式/工具调用/图像输入/推理解析逐项标注
- MCP 客户端与服务器双端实现，支持 stdio 与 Streamable HTTP
- MCP Bridge 独立 CLI：聚合多服务器工具并在 HTTP 与 stdio 间转换
- ACP 宿主：在 Qt 编辑器中接入 Claude Code、Codex 等编码代理

## 适用场景

- 在 Qt Widgets/Qt Quick 应用中接入大模型对话与流式回复
- 让模型调用自有 C++ 工具函数（查文档、查数据库）
- 把应用发布为 MCP 服务器共享工具、资源和提示词
- 在自有编辑器中通过 ACP 托管编码代理会话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: LLMQore is a Qt/C++ library for cloud and local language models, MCP clients
> L21: - **LLM REST API** — Stream replies into a chat panel, send
> L26:  own tools, resources and prompts through the Model Context Protocol.

## 星数曲线

```mermaid
xychart-beta
    title "Palm1r/llmqore 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 53 --> 63
    line [54, 56, 57, 58, 59, 61, 62, 62]
```

2026-11-27 54 → 2026-12-26 62（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d57a1b72ad20` · [字段定义](../../DATASET.md)*
