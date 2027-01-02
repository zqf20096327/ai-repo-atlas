# anis-sadji/Ruche-agent

⭐ 8 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/anis-sadji/Ruche-agent) · 个人维护

**本地优先的多智能体桌面助手，16 个专用 Agent 分工执行任务**

面向注重隐私与本地控制的桌面用户的多智能体助手：主 Agent 将任务委派给 16 个专用子 Agent（办公文档、代码、桌面控制、邮件日历、浏览器、抓取、深度研究、数据库、RAG 等），子 Agent 在独立上下文运行并只回传结果。接入方式覆盖云端 API、本地服务器（Ollama/LM Studio/vLLM）与内嵌 GGUF 模型；通过紧凑工具声明、按需加载、本地语义过滤与待办清单执行循环控制 token 消耗。轻量安装与约 5GB 完整安装两种方式，依赖 Node.js 20+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个专用子 Agent，后台隔离运行并回传最终结果
- 支持云端 API、Ollama 等本地服务器与内嵌 GGUF（node-llama-cpp）三种模型接入
- 本地语义过滤（bge-m3/ONNX）按需注入工具与记忆
- 聊天输入框内置矢量绘图板，支持 SVG 导出与本地 Whisper 语音听写

## 适用场景

- 让 Agent 读写 Excel/Word/PDF 并自动完成多步骤文档任务
- 本地模型下离线使用桌面助手，数据不出本机
- 通过浏览器/抓取 Agent 自动化网页操作与信息提取
- 本地文件夹索引与语义搜索建立个人知识库

## 场景标签

`多智能体` `RAG` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Autonomous, local-first multi-agent desktop assistant
> L11: - **Cloud APIs**: Anthropic (Claude), OpenAI, Google Gemini, Groq, DeepSeek, Mistral, OpenRouter, Together, xAI, Fi
> L48: There are 16 agents today, and you can add many more without hurting performance: each new agent keeps its own tool

## 星数曲线

```mermaid
xychart-beta
    title "anis-sadji/Ruche-agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-31 8 → 2027-01-02 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `cd753b665ba7` · [字段定义](../../DATASET.md)*
