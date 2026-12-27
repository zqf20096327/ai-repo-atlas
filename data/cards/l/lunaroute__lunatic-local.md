# lunaroute/lunatic-local

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/lunaroute/lunatic-local) · 组织维护

**在本地硬件运行 agent 背后模型的推理服务器**

单二进制的本地推理引擎与 OpenAI 兼容服务器：为 Claude Code、Codex 等编码 agent 或自建 agent 提供生成与工具调用端点，同一模型权重共享 GPU 前缀缓存，并可经 /v1/decisions 端点输出结构化决策（是/否概率、评分）。原生 Metal、CUDA、Vulkan 内核覆盖 Apple Silicon、NVIDIA、AMD 与 Intel Arc，支持 MTP/DFlash 投机解码、GGUF 权重缓存与 MoE 专家流式读取，配套 probe/catalog 命令按硬件估算模型适配。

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

- 暴露 OpenAI Responses 与 Anthropic Messages 兼容端点，流式工具调用
- 生成与决策两种模式共享同一模型权重与 GPU 前缀缓存
- 原生 Metal/CUDA/Vulkan 内核，支持多 GPU（TP=2/4）与 MoE 专家 NVMe 流式加载
- probe/catalog 命令按硬件估算内存占用与量化预设

## 适用场景

- 让编码 agent 在自己机器上读取文件、改代码、跑测试
- 用同一模型对失败测试路由或给修复方案打分
- 本地运行语音转写、说话人分离与文本转语音
- 16 GB 内存预算下选择合适量化运行 35B 级 MoE 模型

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L17: `lunatic-local` runs the model behind your agent on your own hardware. Connect **Claude Code**, **Codex**, **Pi**, 
> L22: - **Find a model that fits.** `lunatic-local probe` estimates memory use for your hardware. Native Metal, CUDA, and
> L87: |Generation|Code, explanations, or tool calls on supported models|`/v1/responses` · `/v1/messages` · `/v1/chat/comp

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dfefbcf2f576` · [字段定义](../../DATASET.md)*
