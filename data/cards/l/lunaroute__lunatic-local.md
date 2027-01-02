# lunaroute/lunatic-local

⭐ 25 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lunaroute/lunatic-local) · 组织维护

**本地运行 LLM/视觉/语音推理服务器，为 agent 提供兼容 API**

单二进制的本地推理服务器：在自己硬件上运行 agent 背后的模型，通过 OpenAI Responses 与 Anthropic Messages API 流式返回工具调用，供 Claude Code、Codex 等客户端接入。支持 Metal/CUDA/Vulkan 原生内核、前缀缓存、生成与结构化决策共用同一模型权重与 GPU 缓存，覆盖代码生成、翻译、语音转写、说话人分离与 TTS。提供 catalog/probe 命令按硬件浏览模型预设；超大模型可转向同公司 LunaRoute 托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制，原生 Metal、CUDA、Vulkan 内核
- OpenAI Responses 与 Anthropic Messages API 兼容端点，支持工具调用流
- 生成与决策两种模式共用模型权重与 GPU 前缀缓存
- probe 命令按本机硬件估算内存占用

## 适用场景

- 让 Claude Code/Codex 等 agent 使用本地模型执行文件读写与代码任务
- 在无网络环境下运行语音转写、说话人分离与 TTS
- 用同一模型对测试日志做诊断并输出结构化决策
- 按自己 GPU/内存挑选合适的模型与量化方案

## 场景标签

`推理引擎` `语音识别` `语音合成` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: `lunatic-local` runs the model behind your agent on your own hardware. Connect **Claude Code**, **Codex**, **Pi**, 
> L22: - **Find a model that fits.** `lunatic-local probe` estimates memory use for your hardware. Native Metal, CUDA, and
> L103: |Generation|Code, explanations, or tool calls on supported models|`/v1/responses` · `/v1/messages` · `/v1/chat/com

## 星数曲线

```mermaid
xychart-beta
    title "lunaroute/lunatic-local 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 26
    line [14, 15, 17, 18, 20, 21, 22, 24, 25, 25]
```

2026-12-20 14 → 2027-01-02 25（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `afd76e570780` · [字段定义](../../DATASET.md)*
