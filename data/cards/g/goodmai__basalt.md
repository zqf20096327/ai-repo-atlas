# goodmai/basalt

⭐ 35 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/goodmai/basalt) · [官网](https://bas-alt.vercel.app) · 组织维护

**把 Mac 变成本地 LLM 服务器的 Swift 推理服务**

面向 Apple Silicon 的本地推理服务器：单个 Swift 6.4 二进制以 MLX/Metal 运行开源权重模型，同时提供 OpenAI API、Anthropic API 与 MCP 三种接口，并附带原生 macOS 应用。支持 LoRA 系列微调与量化后调优、docker-compose 多模型编排、SSD 流式加载超内存模型，以及基于参考 logits 的回归测试（GoldenLogitsTests）。运行时无 Python 依赖，除用户主动要求外不使用云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制提供 OpenAI API、Anthropic API 与 MCP 三种接口
- GoldenLogitsTests 在每次推理路径变更时回放记录的提示并比对 logits
- 通过 SSD expert prefetch 运行大于内存的模型（37.7 GB MoE 零 swap）
- 支持 DoRA/AdaLoRA/PiSSA 等多种 PEFT 微调方法与量化后调优

## 适用场景

- 在本机为 OpenAI SDK、Claude Code、Cursor 等工具提供本地模型后端
- 在 Mac 上对开源权重模型做 LoRA 蒸馏与量化调优
- 用 docker-compose 组合聊天、TTS 等多模型流水线

## 场景标签

`编码 Agent` `语音合成` `微调` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: > Serve, train, quantize, compose and dissect open LLMs, neural TTS, ASR, OCR and vision models (plus image/video/TT
> L42: **Five things in one repo:** a local inference server your tools already know how to talk to, LoRA distillation and
> L105: - **Claude Code on your own GPU in one line.** `ANTHROPIC_BASE_URL=http://localhost:8080 ANTHROPIC_AUTH_TOKEN=loca

## 星数曲线

```mermaid
xychart-beta
    title "goodmai/basalt 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 37
    line [11, 16, 17, 18, 20, 21, 25, 27, 31, 35]
```

2026-12-06 11 → 2026-12-19 35（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8bff0617271d` · [字段定义](../../DATASET.md)*
