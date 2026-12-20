# Pipelex/pipelex

⭐ 951 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Pipelex/pipelex) · [官网](https://pipelex.com) · 组织维护

**用编码 agent 构建多步 AI 方法，并以 MCP/webapp/API 运行**

Pipelex 提供 MTHDS 开放标准的 .mthds 方法文件：用自然语言向编码 agent 描述流程，由 Pipelex Code 插件生成链式调用 LLM、OCR、图像生成的确定性多步方法。同一方法可从聊天机器人（Pipelex MCP）、生成的 webapp、TypeScript/Python SDK 或 HTTP API 运行。运行时可托管于 Pipelex API（无需自有 provider key），也可本地运行并接入自选模型供应商。Python 包经 uv 安装，附 CLI（init/doctor/run）与 VS Code 语法高亮扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .mthds 声明式方法文件，支持跨模型路由、结构化输出解析与流水线编排
- Pipelex Code 插件适配 Claude Code/Codex/Mistral Vibe，含方法校验 hook 与 design/run/catalog 技能
- 托管 API 与 Bring Your Own Keys/本地模型（Ollama、vLLM、LM Studio、llama.cpp）三种运行方式
- 同一方法多执行目标：MCP 连接器、脚手架 webapp、类型化 SDK 调用、POST /v1/start API

## 适用场景

- 让编码 agent 搭建发票提取等结构化 AI 流程并反复运行
- 把团队的方法挂到聊天机器人里直接调用
- 把 AI 方法以 API 形式接入自己的软件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Pipelex lets you build AI methods with your coding agent and run them anywhere: as an MCP for chatbots, as a webapp
> L96: This repository is the Pipelex runtime: the Python package that reads a `.mthds` file and runs it. Install it and r
> L177: A method is a reusable, typed AI procedure, written in MTHDS, an open standard, and saved as a `.mthds` file. Each

## 星数曲线

```mermaid
xychart-beta
    title "Pipelex/pipelex 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-20"]
    y-axis "stars" 949 --> 953
    line [951, 952, 951, 950, 951, 950, 951, 951]
```

2026-11-21 951 → 2026-12-20 951（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `93403da48b82` · [字段定义](../../DATASET.md)*
