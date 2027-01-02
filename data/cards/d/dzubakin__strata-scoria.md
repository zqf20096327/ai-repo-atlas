# dzubakin/strata-scoria

⭐ 6 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dzubakin/strata-scoria) · 个人维护 · 中文 README

**面向 8-16 GB 显卡运行大型 MoE 模型的本地 LLM 引擎分支**

Strata 的分支（基于 v0.2.29，MIT），定位为本地 LLM 推理引擎。核心机制是浮动专家层：固定一组常驻专家，外加可浮动槽位由影子路由器按对话需求换入换出 SSD 上的专家，使 512 专家的 Qwen3.8-Flash-Next 这类 75-84 GB GGUF 模型在 8-16 GB 显存、32-48 GB 内存的 Linux 机器上运行。所有改动通过开关启用，不设开关时行为与上游一致。提供 Qwen4-35B-A3B 支持、DFlash2 投机解码起草与内存调节开关，速度与内存变化以配对测量和 95% 区间给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浮动专家层：固定基座 + 浮动槽位 + 影子路由器 + 每 16 个 token 的换入换出轮
- 支持 Qwen3.8-Flash-Next（512 专家）与 Qwen4-35B-A3B（q4_lite），GGUF 格式
- 所有分支改动均为 opt-in，不设开关时与上游 v0.2.29 行为一致
- 支持 DFlash2 投机解码起草与专家掩码按工作负载定制（tools/make_masks.py）

## 适用场景

- 在 8-16 GB 显存的消费级显卡上本地运行 512 专家的大型 MoE 模型
- 把 Qwen4-35B-A3B 作为本地日常编码模型部署
- 按自己的提示词记录路由踪迹并定制常驻专家集合
- 在 32-48 GB 内存的机器上降低大模型服务的峰值内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L33: Strata Scoria is a fork of Strata, a local LLM engine, on its v0.2.29 release.
> L34: It is for one setup: a big mixture-of-experts model such as Qwen3.8-Flash-Next or
> L35: Qwen4-35B-A3B on a consumer card with 8-16 GB of VRAM, on Linux. Every fork change is opt-in: with

## 星数曲线

```mermaid
xychart-beta
    title "dzubakin/strata-scoria 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-21", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [5, 4, 5, 6, 6]
```

2026-12-10 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `300a250d8092` · [字段定义](../../DATASET.md)*
