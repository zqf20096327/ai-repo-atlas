# lunaroute/lunatic-local

⭐ 25 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lunaroute/lunatic-local) · 组织维护

**在本地硬件上运行 agent 所需模型的推理服务器**

lunatic-local 以单一二进制在本地硬件上运行 agent 背后的模型，提供 OpenAI Responses 与 Anthropic Messages 兼容端点，支持工具调用流式传输、前缀缓存复用，以及同一模型权重上的生成与结构化决策两种推理模式。覆盖文本生成、视觉、翻译、语音转写、说话人分离与 TTS 任务，通过 catalog 与 probe 命令按硬件浏览和估算模型预设。引擎读取 GGUF 与部分原生 checkpoint，支持 Metal/CUDA/Vulkan 内核与推测解码。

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

- 提供 /v1/responses、/v1/messages、/v1/chat/completions 与 /v1/decisions 端点
- 同一服务器上生成与决策共享模型权重和 GPU 前缀缓存
- catalog 与 probe 命令按硬件浏览模型/量化预设并估算内存占用
- 支持 Metal、CUDA、Vulkan 内核及 DFlash-2、MTP 等推测解码

## 适用场景

- 为 Claude Code、Codex 等本地 agent 提供自托管模型后端
- 在本地 GPU 上跑代码生成、视觉与决策任务
- 用语音转写、说话人分离与 TTS 构建语音 agent

## 场景标签

`推理引擎` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L17: `lunatic-local` runs the model behind your agent on your own hardware. Connect **Claude Code**, **Codex**, **Pi**, 
> L19: - **Use your agent's tools.** Stream tool calls and send results back through the OpenAI Responses or Anthropic Mes
> L99: |Generation|Code, explanations, or tool calls on supported models|`/v1/responses` · `/v1/messages` · `/v1/chat/comp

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `23552c70a18f` · [字段定义](../../DATASET.md)*
