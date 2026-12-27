# lunaroute/lunatic-local

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lunaroute/lunatic-local) · 组织维护

**在本地硬件上为 AI agent 运行模型的推理服务器**

单二进制的本地推理服务器：在用户自己的硬件上运行 agent 所依赖的模型，通过 OpenAI Responses 与 Anthropic Messages API 暴露生成与工具调用端点，另提供 /v1/decisions 结构化决策端点。支持前缀缓存、推测解码（MTP/DFlash/BurstEdit）、GGUF 与部分原生长度权重读取，提供 probe/catalog 命令按硬件估算内存与浏览量化预设。覆盖文本生成、视觉、翻译、语音转写、说话人分离与 TTS。服务器只负责推理，不执行命令。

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

- OpenAI Responses 与 Anthropic Messages API 端点，流式工具调用
- 生成与决策共享同一模型权重与 GPU 前缀缓存
- 原生 Metal/CUDA/Vulkan 后端与推测解码（MTP/DFlash-2）
- probe/catalog 命令按硬件估算内存与列出量化预设，不下载权重

## 适用场景

- 让 Claude Code、Codex 等本地 agent 使用自己硬件上的模型
- 在同一服务上用小模型做测试失败路由、修复评分等结构化决策
- 本地运行语音转写、说话人分离与 TTS 流水线

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L17: `lunatic-local` runs the model behind your agent on your own hardware. Connect **Claude Code**, **Codex**, **Pi**, 
> L22: - **Find a model that fits.** `lunatic-local probe` estimates memory use for your hardware. Native Metal, CUDA, and
> L98: |Generation|Code, explanations, or tool calls on supported models|`/v1/responses` · `/v1/messages` · `/v1/chat/comp

## 星数曲线

```mermaid
xychart-beta
    title "lunaroute/lunatic-local 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13 --> 21
    line [14, 15, 17, 18, 20, 20]
```

2026-12-20 14 → 2026-12-27 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6b947400f833` · [字段定义](../../DATASET.md)*
