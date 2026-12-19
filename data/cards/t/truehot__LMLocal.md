# truehot/LMLocal

⭐ 38 · C# · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/truehot/LMLocal) · [官网](https://marketplace.visualstudio.com/items?itemName=7gsocvrdqco5wtvsp3nuym3pxrwnwxxr7yuow4ymkl5of6epygaa.LMLocal) · 个人维护

**面向 Visual Studio 2022/2026 的 AI 编码助手扩展**

以 Visual Studio 扩展（VSIX/Marketplace）形式分发，在 IDE 内提供聊天窗口，支持编辑文件、运行构建/测试并在 Changes 面板一键回滚。默认写操作关闭、只读，需在设置中显式开启。后端可接 LM Studio、Ollama、Jan、Llama.cpp、Unsloth 本地服务器或任意 OpenAI 兼容 API；另有代码搜索、构建测试、架构与评审等专用 subagent，各配独立模型。内置本地 FIM 模型驱动的行尾多行补全，支持 MCP（stdio/http）扩展工具。需 VS 2022 17.8+ 或 2026 及 Edge WebView2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读、写工具需显式开启，Changes 面板一键回滚
- 支持 LM Studio/Ollama/Jan/Llama.cpp/Unsloth 本地引擎与 OpenAI 兼容云 API
- 专用 subagent（搜索/构建测试/架构/评审），主模型接收压缩结果以减少 token
- MCP（stdio/http）扩展外部工具

## 适用场景

- 在 VS 2022/2026 内对话式编辑代码并运行构建与测试
- 通过 LM Studio/Ollama 等本地引擎在离线环境使用编码助手
- 用本地 FIM 模型获得行尾多行补全
- 接入 MCP 为助手添加外部工具

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **LM Local** is an AI coding assistant for Visual Studio 2022/2026 with agentic capabilities. It works with local en
> L33: - **🔌 MCP Extensibility** – Add external tools via Model Context Protocol (stdio/http).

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `452dae6219b8` · [字段定义](../../DATASET.md)*
