# DevDock-AI/Speedy

⭐ 171 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，长上下文多卡运行**

面向消费级 GPU（RTX 20-50 系）与 Apple Silicon 的本地 LLM 推理引擎，Strata 的分叉。Setup 检测显卡与 RAM 自动生成配置，将 MoE 专家分层放 GPU 与 RAM，并用自调优 drafter 做投机解码以提升长上下文速度。支持 Qwen4、Qwen3.8-Flash-Next、DeepSeek、GLM、Mistral 等模型，单卡 512K、双卡 1M 上下文，提供 OpenAI 与 Anthropic 兼容 API。许可为个人非商业用途，商业使用需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容 API，可接入 OpenCode、Claude Code、Codex CLI 等编码 agent
- 单卡 512K、双卡最高 1M token 上下文
- MoE 专家分层驻留 GPU/RAM 加 drafter 投机解码的推理机制
- Setup 运行新引擎与旧引擎对比约三分钟并保留更优者

## 适用场景

- 在自己电脑上本地运行大模型写代码
- 给已有编码 agent 配本地推理后端
- 在单卡或双卡消费级 GPU 上处理超长上下文文档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Speedy LLM inference
> L115: Point OpenCode, Claude Code, Codex CLI or any OpenAI or Anthropic client at `http://127.0.0.1:8080/v1`
> L165: A model like these is a team of small experts, and each word needs only a few of them. Speedy keeps the busiest on

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 145 --> 173
    line [147, 148, 149, 150, 152, 156, 157, 159, 162, 163, 164, 165, 167, 170, 171, 171]
```

2026-11-29 147 → 2026-12-28 171（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e6358d205540` · [字段定义](../../DATASET.md)*
