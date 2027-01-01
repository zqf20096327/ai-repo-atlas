# TandemLLM/TandemEngine

⭐ 112 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎：自投机解码，暴露 OpenAI 兼容 API**

TandemLLM 项目的推理引擎组件，设计运行于一台 NVIDIA DGX Spark，通过脚本下载并校验（sha256）Hugging Face 上的公开量化权重后启动，在端口 8000 提供 OpenAI 兼容 API。核心机制为自投机解码：小 drafter 猜测后续 token，主模型一次批量验证，首个不一致处由主模型自身 token 接管，输出与贪心解码文本一致（文档记载一处 ulp 级例外）。支持 NVFP4 与多档 EXL3 量化档位，附 KL、top-1 一致率与分场景 tok/s 基准表；聊天层 TandemApp 处于 beta，未纳入测速。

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

- 自投机解码：drafter 猜测、主模型单次批量验证，输出等于贪心解码文本
- 支持 NVFP4 与 EXL3 六档量化，每档给出 KL vs BF16 与速度表
- use-profile.sh 下载权重并校验 hub sha256，无需 Hugging Face token
- 一条命令可为自有 GPU 与模型生成基准报告页

## 适用场景

- 在一台 DGX Spark 上自托管多款开源模型并提供 OpenAI 兼容 API
- 按显存与质量需求在多个 EXL3/NVFP4 量化档位间选择
- 复现或生成自己的推理速度基准报告

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo
> L32: Start with docs/setup.md, section "A new box from the command line". On a new DGX Spark it takes three commands: `i

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 85 --> 114
    line [87, 90, 94, 97, 99, 101, 103, 104, 107, 108, 109, 110, 111, 112, 112]
```

2026-12-02 87 → 2027-01-01 112（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `91b043ef7873` · [字段定义](../../DATASET.md)*
