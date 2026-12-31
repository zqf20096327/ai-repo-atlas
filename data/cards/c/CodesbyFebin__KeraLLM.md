# CodesbyFebin/KeraLLM

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/CodesbyFebin/KeraLLM) · [官网](https://codesbyfebin.github.io/KeraLLM/) · 个人维护

**面向马拉雅拉姆语开发者的多模态 LLM 工作区与语音代理**

马拉雅拉姆语优先的 AI 工作区：Next.js 15 前端 + Python FastAPI 网关 + GPU 推理服务 + MCP STDIO 服务器 + 训练/评测工具。文本生成通过 OpenAI 兼容接口对接 vLLM 端点，支持流式输出与工具调用；媒体侧提供 PNG/WAV 适配器与 RQ/Redis 视频生成队列；语音链路为浏览器录音→ASR→LLM→TTS；训练工具覆盖分词器训练、SFT、DPO 与 safetensors 导出。状态为 pre-release，需自行配置推理 checkpoint 与凭据；部署依赖 Python 3.12、Node 22/24、pnpm，支持 Docker Compose 与 Kubernetes 清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容流式文本生成与受限工具调用，需自配 vLLM 端点
- 浏览器录音→ASR→LLM→TTS 语音链路及音频文件替代输入
- 本地浏览器 studio：Transformers.js/WebLLM/wllama/Chrome Prompt API 多运行时
- 训练/评测工具链：分词器训练、SFT、DPO、safetensors 校验

## 适用场景

- 为马拉雅拉姆语/英语场景搭建自托管的聊天与语音问答服务
- 对接自有 vLLM 端点做多模态（文本/图像/视频/语音）生成
- 本地浏览器内运行小模型进行离线推理实验
- 进行语料清洗、分词器训练与监督微调实验

## 场景标签

`模型评测` `语音合成` `视频生成` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L18: Malayalam-first AI workspace. A Next.js 15 web application, Python gateway,
> L23: A Malayalam-first multimodal LLM + dedicated voice agent
> L101: - Streaming OpenAI-compatible text and bounded tool calls; Malayalam/English prompt.

## 星数曲线

```mermaid
xychart-beta
    title "CodesbyFebin/KeraLLM 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b11e3cbfed04` · [字段定义](../../DATASET.md)*
