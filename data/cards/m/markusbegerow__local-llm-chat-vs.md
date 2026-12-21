# markusbegerow/local-llm-chat-vs

⭐ 34 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/markusbegerow/local-llm-chat-vs) · [官网](https://marketplace.visualstudio.com/items?itemName=MarkusBegerow.local-llm-chat-vs) · 个人维护

**面向 Visual Studio 开发者的本地 LLM 聊天扩展**

一个 Visual Studio 2022 扩展（VSIX 安装），在 IDE 内提供与本地大语言模型对话的工具窗口：支持读取文件、列目录、通配符搜索、发送活动文件到上下文，AI 可通过 ```file 块建议生成文件并经确认写入。默认仅本地运行，通过 OpenAI 兼容端点接入 Ollama、LM Studio 或 OpenAI API。要求 VS 2022 17.0+ 与 .NET Framework 4.7.2+，需自行运行一个本地 LLM 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OpenAI 兼容端点接入 Ollama、LM Studio、OpenAI 等后端
- 内置 /read /list /search /workspace 等斜杠命令与解决方案上下文集成
- AI 文件建议带确认提示、路径校验与目录外访问防护
- 默认本地运行，不配置远程端点时不发起外部请求

## 适用场景

- 在 Visual Studio 内向本地模型提问并分析当前代码文件
- 让 AI 基于解决方案上下文建议生成新文件
- 离线/私有环境下进行代码问答与重构讨论

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **A powerful Visual Studio extension for chatting with local Large Language Models directly in your IDE—completely p
> L17: - **OpenAI-Compatible**: Works with Ollama, LM Studio, OpenAI, and any OpenAI-compatible endpoint
> L47: - **Local LLM Server**: Ollama, LM Studio, or compatible OpenAI API endpoint

## 星数曲线

```mermaid
xychart-beta
    title "markusbegerow/local-llm-chat-vs 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-22 34 → 2026-12-21 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e5f1b072be91` · [字段定义](../../DATASET.md)*
