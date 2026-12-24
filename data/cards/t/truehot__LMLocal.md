# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**面向 VS 2022/2026 开发者的 AI 编码助手扩展**

以 Visual Studio 扩展（VSIX/Marketplace）形式分发的 AI 编码助手：在 IDE 内提供聊天窗格，可读写文件、运行构建与测试，变更记录在 Changes 面板并支持一键回滚；默认只读，写工具需在设置中显式开启。支持本地引擎（LM Studio、Ollama、Jan、Llama.cpp、Unsloth 本地服务器端口）与云 API（Anthropic Messages、OpenAI Responses、任意 OpenAI 兼容端点），另含子代理、本地 FIM 行内补全与 MCP 工具扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮对话中编辑文件、运行构建/测试，变更面板一键回滚
- 本地引擎与云 API 双通道接入，模型/提供商热切换
- 专用子代理分别负责代码搜索、构建测试、架构与评审，主模型收到压缩结果以减少 token
- 本地 FIM 模型驱动的行内 ghost-text 补全与 MCP (stdio/http) 工具扩展

## 适用场景

- 在 Visual Studio 里不切窗口地与 LLM 对话改代码
- 让 AI 跑构建/测试并自动应用修改，事后可回滚
- 用本地模型（LM Studio/Ollama 等）做离线代码补全与问答
- 通过 MCP 接入外部工具扩展助手能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L28: - **🌐 Local & Cloud LLMs** – Works with LM Studio, Ollama, Jan, Llama.cpp, Unsloth and cloud providers (Anthropic, 
> L41: - [x] **An AI Backend / Provider** (choose one):

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-25 33 → 2026-12-24 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ba58925881b9` · [字段定义](../../DATASET.md)*
