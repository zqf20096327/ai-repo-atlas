# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**VS 2022/2026 的 AI 编程助手扩展，接本地与云端 LLM**

面向 Visual Studio 用户的 AI 编程助手扩展：在 IDE 内提供聊天与代理操作，可读取/编辑文件、运行构建与测试，所有写入操作默认关闭、需在设置中显式开启并在 Changes 面板一键回滚。支持 LM Studio、Ollama、Jan、Llama.cpp、Unsloth 本地引擎及 Anthropic、OpenAI 与 OpenAI 兼容 API。内含多个专用子代理、本地 FIM 模型行内补全、C# 脚本执行（默认关闭）与 MCP 工具扩展。安装走 VS Marketplace 或 VSIX。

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

- 本地引擎（LM Studio/Ollama/Jan/Llama.cpp/Unsloth）与云端 API 双路径接入
- 子代理机制：代码搜索、构建测试、历史查找、架构与审查各用独立模型
- 写入工具默认禁用，变更面板一键回滚
- 本地 FIM 模型提供多行 ghost-text 行内补全，支持 MCP 扩展

## 适用场景

- 在 Visual Studio 内不切应用直接与 LLM 对话改代码
- 用本地模型做代码补全与解释报错，代码不出本机
- 让子代理分别处理检索、构建测试与代码审查以节省主模型 token

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L41: - [x] **An AI Backend / Provider** (choose one):
> L52: ### Option 1: Visual Studio Marketplace (Recommended)

## 星数曲线

```mermaid
xychart-beta
    title "truehot/LMLocal 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-21"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-11-22 33 → 2026-12-21 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d6d262e7c8c` · [字段定义](../../DATASET.md)*
