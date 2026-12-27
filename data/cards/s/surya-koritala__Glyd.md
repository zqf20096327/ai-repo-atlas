# surya-koritala/Glyd

⭐ 182 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/surya-koritala/Glyd) · [官网](https://surya-koritala.github.io/Glyd/guide/) · 个人维护

**本地/多 GPU 服务器运行开源 LLM 的 Rust 推理引擎**

用 Rust 编写、自带 CUDA kernel 的开源 LLM 推理引擎：对模型权重做无损或有损压缩（penguin 到 hummingbird 五个层级），按本机 GPU/RAM/磁盘规划模型分布，并通过 OpenAI、Anthropic、Ollama 兼容 API 提供服务，无需 Python。面向从笔记本 GPU 到多 GPU 服务器的使用者，提供 fit/run/serve 等 CLI 子命令、后台服务、Prometheus 指标与 localhost 默认监听等运维与安全配置；CPU 后端可运行但速度慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级压缩（含无损 penguin 与 MoE 专家 2-3 bit 的 hummingbird）加自动规划器按硬件选级
- OpenAI、Anthropic、Ollama 三种兼容 API，单程序无 Python
- 支持 GGUF、AWQ、GPTQ、NVFP4、MLX、bitsandbytes 等多种 checkpoint 格式读取
- 多 GPU 分层部署（Supported）与多机集群 glyd cluster（Experimental）

## 适用场景

- 在没有 Python 环境的机器上跑开源 LLM 并暴露兼容 API
- 把大模型按显存/内存/磁盘规划压缩到笔记本或服务器上运行
- 给 Open WebUI、Continue、Claude Code、LangChain 等工具接入自托管模型
- 多 GPU 或多机环境下切分部署单个大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Glyd is an open-source inference engine for large language models, written in Rust with its own CUDA kernels. It
> L142: |APIs|OpenAI (Chat Completions, Responses), Anthropic Messages, Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "surya-koritala/Glyd 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 181 --> 188
    line [186, 187, 186, 187, 186, 185, 184, 183, 182, 183, 182, 182]
```

2026-11-28 186 → 2026-12-27 182（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `413cc0a1fe8e` · [字段定义](../../DATASET.md)*
