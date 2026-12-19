# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**VS 2022/2026 的 AI 编码助手扩展，接入本地与云端 LLM**

以 Visual Studio 扩展（Marketplace/VSIX 安装）形式提供的 AI 编码助手，在 IDE 内提供聊天、代理式编辑文件、构建与运行测试、多角色子代理（代码搜索、构建测试、架构、审查等，各自独立模型）、错误与断点解释、以及基于本地 FIM 模型的行尾多行补全。默认写操作关闭，写工具需在设置中显式开启，所有改动在 Changes 面板记录并支持一键回滚。后端支持 LM Studio、Ollama、Jan、Llama.cpp、Unsloth 本地服务及任意 OpenAI 兼容 API，并通过 MCP（stdio/http）扩展外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 LM Studio/Ollama/Jan/Llama.cpp/Unsloth 本地引擎与 OpenAI 兼容云 API
- 专用子代理（搜索/构建测试/架构/审查），各自使用独立模型
- 默认只读，写工具显式开启，Changes 面板一键回滚
- MCP（stdio/http）扩展外部工具

## 适用场景

- 在 Visual Studio 内不切换应用完成代码编辑与测试运行
- 用本地运行的大模型辅助编码，代码不出本机
- 为复杂任务调用专用子代理以减少主模型 token 消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L28: - **🌐 Local & Cloud LLMs** – Works with LM Studio, Ollama, Jan, Llama.cpp, Unsloth and cloud providers with an Open
> L49: ## 🚀 Installation

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-20 33 → 2026-12-19 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `36e892dcf7cf` · [字段定义](../../DATASET.md)*
