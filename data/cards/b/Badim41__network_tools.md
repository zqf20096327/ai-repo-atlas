# Badim41/network_tools

⭐ 31 · Jupyter Notebook · 推送 2026-11-24 · [GitHub](https://github.com/Badim41/network_tools) · 个人维护

**统一 API 封装库：多模型文本/图像/视频/音频/嵌入调用**

Python 库，通过第三方 OpenAI 兼容端点调用多家供应商的模型：文本对话（含 function calling、文件输入）、图像生成与编辑（去背景/inpaint/upscale 等）、视频生成、音乐生成、TTS、音效生成、语音识别与文本嵌入。提供同步/异步客户端、按 Credit 计费（通过 Telegram 机器人获取密钥与余额）、各模型价格表及 CURL 示例。安装方式为 pip 直接从 GitHub 仓库安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同步/异步客户端封装 OpenAI 兼容端点，覆盖文本、图像、视频、音乐、TTS、STT、嵌入
- 支持 OpenAI/MCP 格式的 function calling（tools 参数）
- 支持通过 LangChain OpenAIEmbeddings 调用嵌入模型
- 提供各模型 Credit 计价表与 CURL 请求示例

## 适用场景

- 用一个 Python 库调用多家供应商的文本与多模态模型
- 为应用批量生成图像、视频或音乐
- 为 RAG 或语义搜索生成文本嵌入向量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: ﻿# NetworkToolsAPI (Python)
> L102: pip install git+https://github.com/Badim41/network_tools.git
> L114: api_key = "your_api_key_here"

## 星数曲线

```mermaid
xychart-beta
    title "Badim41/network_tools 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-23 30 → 2026-12-22 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f72370862cb` · [字段定义](../../DATASET.md)*
