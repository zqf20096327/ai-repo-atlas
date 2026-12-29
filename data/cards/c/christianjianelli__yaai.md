# christianjianelli/yaai

⭐ 35 · ABAP · MIT · 推送 2026-12-27 · [GitHub](https://github.com/christianjianelli/yaai) · 个人维护

**为 ABAP/SAP 环境接入多个 LLM API 并开发 AI Agent 的工具库**

以 ABAP 类库形式提供的工具集，通过 abapGit 安装到 SAP 系统中，封装对多家 LLM API 的调用：多轮对话管理、function/tool calling、RAG、图像与文件输入（1.2.3 起）。主要面向 ABAP 开发者构建、测试和验证 AI Agent。要求 ABAP 7.52+、abapGit 与开发者权限；MIT 许可，按现状提供无担保。配套 Cockpit、Function Calling Library 与 UI 等独立项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI/Anthropic/Gemini/Mistral/Ollama/SAP AI Core 等多家 API
- Tool/Function Calling 可让 LLM 触发 ABAP 方法
- 内置多轮对话管理与完整会话历史
- 1.2.3 版起全 API 支持图像与文件输入

## 适用场景

- 在 SAP 系统内通过 ABAP 代码调用 LLM 完成对话任务
- 构建能调用 ABAP 业务逻辑的 AI Agent
- 结合企业数据做 RAG 增强的 SAP 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4: This repository provides a set of tools designed to facilitate Artificial Intelligence capabilities within ABAP envi
> L23: - **AI Agents Development**: The primary focus of the ABAP AI tools is AI Agent development. All tooling is specifi

## 星数曲线

```mermaid
xychart-beta
    title "christianjianelli/yaai 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-30 34 → 2026-12-29 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `15725472a50d` · [字段定义](../../DATASET.md)*
