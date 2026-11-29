# TandemLLM/TandemEngine

⭐ 87 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**在 DGX Spark 上以自推测解码运行大模型的本地推理引擎**

TandemEngine 是 TandemLLM 面向单台 NVIDIA DGX Spark 的推理引擎，通过 OpenAI 兼容 API（/v1/completions）提供服务。核心机制是推测解码：小 drafter 猜测后续 token，大模型一次批量校验，首个不一致处由大模型给出自身 token。支持多组量化档位（NVFP4/EXL3/GGUF），提供 use-profile.sh 脚本下载权重、校验 sha256 并在 8000 端口启动引擎；聊天应用 TandemApp 另行提供。逐档位公布 KL 与 top-1 对齐 BF16 的质量数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推测解码机制：drafter 猜测、大模型批量校验，输出为模型贪心解码文本
- 多种量化档位（NVFP4/EXL3/GGUF），每档公布 KL 与 top-1 对齐指标
- use-profile.sh 下载权重、sha256 校验并在 8000 端口启动，无需 Hugging Face token
- OpenAI 兼容 API，一条命令生成自身硬件上的 benchmark 报告

## 适用场景

- 在 DGX Spark 上以 OpenAI 兼容 API 本地运行 27B–122B 级模型
- 按显存与速度需求选择不同量化档位的权重配置
- 对比各档位相对 BF16 的质量损失与解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 81 --> 88
    line [82, 84, 85, 86, 87, 87]
```

2026-11-19 82 → 2026-11-29 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7dea34cb7d41` · [字段定义](../../DATASET.md)*
