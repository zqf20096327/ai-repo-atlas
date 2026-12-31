# Matlan1/localm

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Matlan1/localm) · 个人维护

**本机离线运行 LLM 的桌面/CLI 工具：聊天、编程代理与多模态生成**

LocaLM 是在用户自己的电脑上下载并运行 AI 模型的程序，提供浏览器界面与终端两种使用方式。功能包括流式聊天、可编辑文件并运行测试的编程代理、图像/视频/音乐生成、基于自有文档的带来源问答、定时任务、语音输入朗读等。其服务器以 OpenAI、Anthropic 和 Ollama 兼容 API 及 MCP 对外提供模型访问。支持 Windows/Linux 与 AMD/NVIDIA/Intel 显卡或纯 CPU，macOS 为实验性支持，多数功能以插件形式按需启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 OpenAI、Anthropic、Ollama 兼容 API 与 MCP 对外提供模型访问
- 编程代理可编辑文件并运行测试、展示每处改动
- 支持 GGUF 与 Hugging Face 模型格式
- 网络访问可通过 net_mode off 关闭，聊天联网搜索前需用户确认

## 适用场景

- 在无云依赖的本机环境运行聊天与编程代理
- 通过本地 API/MCP 让其他程序接入本机模型
- 对自己的文档做带来源的问答

## 场景标签

`编码 Agent` `AI 助手` `文档问答` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L10: LocaLM is a program that downloads AI models and runs them on your computer. You use it in the browser or in a term
> L11: programs can use the models through an OpenAI, Anthropic or Ollama compatible API, or through MCP.
> L55: - **Server** with an OpenAI, Anthropic and Ollama compatible API.

## 星数曲线

```mermaid
xychart-beta
    title "Matlan1/localm 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0906c4b2cee4` · [字段定义](../../DATASET.md)*
