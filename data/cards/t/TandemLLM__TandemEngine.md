# TandemLLM/TandemEngine

⭐ 87 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎，提供 OpenAI 兼容 API**

TandemEngine 是 TandemLLM 的推理引擎，面向单台 NVIDIA DGX Spark 本地部署，通过 OpenAI 兼容 API 提供多个模型的文本生成，包括 Qwen3.8-27B、LFM2.5-24B-A2B、Nemotron 3.5 系列、Ornith-1.5-122B 等。核心机制是投机解码：小型 drafter 猜测 token，大模型一次批量校验，首个不一致处由大模型自行产出 token。权重以 NVFP4/EXL3 量化格式发布在 Hugging Face，配套 profile 脚本下载权重、校验 sha256 并在 8000 端口启动服务。聊天层（TandemApp）为 beta 且未纳入测速；Bolt 与 Super VL 的视觉塔未服务。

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

- small drafter + 大模型单遍校验的投机解码，草稿不直达输出
- NVFP4 与多档 EXL3 量化权重，附 KL/top-1 一致性与速度表
- OpenAI 兼容 API，脚本化下载权重并校验 sha256
- 每版本附带可自行生成的 benchmark 报告

## 适用场景

- 在 DGX Spark 上本地运行量化开源模型并接入 OpenAI 兼容客户端
- 需要本地私密部署推理服务、不调用云端 API
- 对比各量化档位的速度与一致性数据后选型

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `6b501b6ab682` · [字段定义](../../DATASET.md)*
