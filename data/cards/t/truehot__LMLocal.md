# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**给 Visual Studio 开发者的带子代理的 AI 编码助手扩展**

面向 Visual Studio 2022/2026 的扩展，在 IDE 内提供聊天与代理式操作：编辑文件、构建、运行测试，并以专用子代理处理代码搜索、构建测试、历史查找、架构与审查等任务，主模型只接收压缩结果。默认所有 AI 工具关闭，用户可按只读/读写分级授权，内置文件工具的改动记录在 Changes 面板并支持一键回滚。通过 Marketplace 或 VSIX 安装，本地引擎需自行安装并启动服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地引擎（LM Studio/Ollama/Jan/Llama.cpp/Unsloth）与云 API（Anthropic/OpenAI/兼容接口）
- 子代理机制：各任务独立模型，主模型消耗更少 token
- AI 工具默认关闭，读/写权限分级切换，文件编辑可一键回滚
- 支持 MCP（stdio/http）扩展外部工具与本地 FIM 模型行内补全

## 适用场景

- 在 Visual Studio 内不切换应用直接与 LLM 对话写代码
- 用本地模型处理不想走云端的代码编辑与解释任务
- 让 AI 在授权下运行 dotnet/npm 命令并执行构建测试
- 通过 MCP 给助手挂接自定义外部工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L46: - **💬 Chat & Agentic Actions** – In‑IDE chat that can edit files, build and run tests; file edits are shown in the 
> L47: - **🌐 Local & Cloud LLMs** – Works with LM Studio, Ollama, Jan, Llama.cpp, Unsloth and cloud providers (Anthropic, 

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-29"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-30 35 → 2026-12-29 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3896188ec1f6` · [字段定义](../../DATASET.md)*
