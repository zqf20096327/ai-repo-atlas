# off-grid-ai/OGAD

⭐ 232 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/off-grid-ai/OGAD) · [官网](getoffgridai.co/pro) · 个人维护

**本地优先的桌面 AI 运行时与工作室：在自有设备运行多模态开源模型**

Off Grid AI 是一个本地优先的桌面 AI 运行时+工作室，内置模型目录并可从 Hugging Face 获取任意 GGUF 模型，推理通过自带开源引擎 OGAI-E（整合 llama.cpp、stable-diffusion.cpp、whisper.cpp、sherpa-onnx、Kokoro）在本机完成。应用包含三部分：聊天/图像生成/语音/Artifacts/RAG 项目的工作室、无密钥的本地 OpenAI 兼容网关（可 headless 运行）、以及付费的 Pro 层（屏幕 OCR 记忆、会议转录、听写、剪贴板历史、审批式执行），Pro 为独立私有包、许可证经 Keygen 激活，许可覆盖 5 台设备。提供 macOS/Windows/Linux 安装包及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OGAI-E 引擎整合 llama.cpp/stable-diffusion.cpp/whisper.cpp/sherpa-onnx/Kokoro，本地推理
- 本地 OpenAI 兼容网关（127.0.0.1:7878），覆盖 chat/images/audio/embeddings 端点，可无 UI headless 运行
- MCP 连接器可在聊天中调用，含预设目录与 token/OAuth 认证
- Pro 层：屏幕 OCR→观察蒸馏、日/实体/回放记忆、本地会议转录、审批队列

## 适用场景

- 在无云、无账号环境下本地使用文本/视觉/图像/语音模型
- 为自建应用提供本地 OpenAI 兼容 API 网关
- 对本地文档做带引用来源的 RAG 问答
- 本地记录并转录会议、屏幕活动与听写内容

## 场景标签

`模型网关` `AI 助手` `图像生成` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L36: Off Grid AI is a **local-first AI runtime** for your desktop. Download open models from the
> L52: 2. **A gateway** — one local OpenAI-compatible API (`http://127.0.0.1:7878/v1`, no key)
> L54: 3. **Off Grid AI Pro** — an always-on private layer that _sees_ your work (screen → OCR),

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/OGAD 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 184 --> 235
    line [188, 189, 191, 194, 199, 201, 203, 205, 208, 210, 214, 213, 216, 217, 218, 219, 220, 221, 224, 226, 227, 229, 231, 231]
```

2026-12-04 188 → 2027-01-02 231（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fa0f0b708841` · [字段定义](../../DATASET.md)*
