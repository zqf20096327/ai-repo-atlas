# DevDock-AI/Speedy

⭐ 165 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，供开发者运行大模型并接入编码 agent**

面向家用游戏显卡与 Mac 的本地 LLM 推理引擎，是 Strata 的调优分支。通过 setup.sh 脚本按硬件下载并配置 Qwen4-35B-A3B、Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash 等模型，在单卡、双卡或 Apple Silicon 上运行，提供 OpenAI 与 Anthropic 兼容的本地 API（默认 127.0.0.1:8080/v1），可接入 OpenCode、Claude Code、Codex CLI 等编码 agent。声明最高 1M 上下文（双卡）、工具调用修复、卡死检测等机制。许可证为 Personal & Non-Commercial，商业使用需书面许可；AMD (HIP) 为实验性支持。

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

- 提供 OpenAI 与 Anthropic 兼容的本地 API 端点
- 支持 Qwen4/Qwen3.8/DeepSeek-V4.1/GLM-5.3/Inkling 等模型家族的 setup 脚本安装
- 双卡最高 1M 上下文，单张 20GB 卡 512K，32GB Mac 200K
- 自带测速配置目录 configs/cards/ 与调优/基准工具脚本

## 适用场景

- 在家用 RTX 显卡上本地运行开源大模型
- 为本地编码 agent 提供自托管的 OpenAI 兼容 API
- 在长上下文（数十万 token）场景下运行问答与代码任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Speedy LLM inference
> L102: Point OpenCode, Claude Code, Codex CLI or any OpenAI or Anthropic client at `http://127.0.0.1:8080/v1`
> L121: |**Qwen4-35B-A3B**|the best start: fast, pictures, long context|`./setup.sh --family qwen4` (guide)|

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 71 --> 173
    line [79, 82, 104, 132, 134, 137, 140, 144, 145, 147, 148, 149, 150, 152, 156, 157, 159, 162, 163, 164, 165, 165]
```

2026-11-18 79 → 2026-12-17 165（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b8ae215e3e3` · [字段定义](../../DATASET.md)*
