# TandemLLM/TandemEngine

⭐ 110 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向开发者的自投机解码本地推理引擎，提供 OpenAI 兼容 API**

TandemEngine 是 TandemLLM 的推理引擎，面向单台 NVIDIA DGX Spark，用小 drafter 模型起草 token、大模型一次校验的投机解码方式输出文本，并声明起草错误不会进入输出。引擎通过 /v1/completions 接口对外服务，提供 NVFP4、EXL3、GGUF 等多种量化档位（附 KL/top-1 与各场景 tok/s 表），内置 ops/use-profile.sh 按配置下载权重、校验 sha256 并在 8000 端口启动。聊天层 TandemApp 另行提供且为 beta，未纳入测速。安装路径为 docs/setup.md 的三条命令，需配合自有权重卡与文档页。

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

- 小 drafter 起草、大模型单次校验的投机解码，输出等于朴素贪心解码文本
- 提供 OpenAI 兼容 /v1/completions 端口 8000 推理服务
- NVFP4/EXL3/GGUF 多档量化，每档附 KL、top-1 与 prose/chat/code/edit/copy 速度表
- use-profile.sh 自动下载权重、sha256 校验并启动引擎，无需 Hugging Face token

## 适用场景

- 在一台 DGX Spark 上自托管大模型推理服务
- 通过 OpenAI 兼容 API 接入本地 LLM 供应用调用
- 按显存预算选择不同量化档位运行 27B 至 122B 模型
- 用一键命令生成自己 GPU 与模型的基准报告页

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 82 --> 111
    line [84, 85, 86, 87, 90, 94, 97, 99, 101, 103, 104, 107, 108, 109, 109]
```

2026-11-25 84 → 2026-12-24 109（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `740675720708` · [字段定义](../../DATASET.md)*
