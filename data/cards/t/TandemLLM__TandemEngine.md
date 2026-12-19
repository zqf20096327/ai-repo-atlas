# TandemLLM/TandemEngine

⭐ 104 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎，以自草稿自校验加速 token 生成**

TandemLLM 的推理引擎（配套应用为 TandemApp），面向单台 NVIDIA DGX Spark。核心机制为投机解码：小型 drafter 猜测后续 token，大模型一遍校验，首个不一致处由模型自己补 token，保证输出与贪心解码文本一致（ulp 除外）。引擎以 OpenAI 兼容 API 供模型（Qwen3.8-27B、LFM2.5、Nemotron 系列、Ornith 等），提供 NVFP4 与多档 EXL3 量化 profile，脚本按 profile 下载权重、校验 sha256 并在 8000 端口启动。限制：一次只服务一个模型，部分模型的视觉塔未提供服务，个别 profile 未验证完整加载。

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

- 投机解码：drafter 起草、大模型一遍校验，输出与贪心解码一致
- 提供 NVFP4 与 EXL3 多档量化 profile，附 KL 与速度表
- OpenAI 兼容 API（/v1/completions），按 profile 一键下载并校验权重
- 每个 release 附基准报告，可用一条命令为自己的 GPU 生成同页

## 适用场景

- 在 DGX Spark 上自托管大模型并通过 OpenAI 兼容 API 接入应用
- 在有限显存内选择合适的 EXL3/NVFP4 量化档位运行模型
- 为本地部署测速并生成可复现的基准报告

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo
> L32: Start with docs/setup.md, section "A new box from the command line". On a new DGX Spark it takes three commands: `i

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 80 --> 106
    line [82, 84, 85, 86, 87, 90, 94, 97, 99, 101, 103, 104, 104]
```

2026-11-20 82 → 2026-12-19 104（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dcafbc800ff4` · [字段定义](../../DATASET.md)*
