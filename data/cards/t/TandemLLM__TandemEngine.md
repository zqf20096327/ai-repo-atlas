# TandemLLM/TandemEngine

⭐ 108 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎，经投机解码加速并提供 OpenAI 兼容 API**

TandemLLM 的推理引擎，面向单台 NVIDIA DGX Spark 设计：小起草模型猜测后续 token，大模型一次批量校验，输出与模型自身贪心解码一致（docs 记录 ulp 边界例外）。支持 NVFP4 与 EXL3 量化档位，内置 Sha256 权重校验与 profile 一键下载脚本，经 /v1/completions 提供 OpenAI 兼容接口。自带应用层 TandemApp（聊天/模型/集群管理）处于 beta。基准测试均基于该引擎发布页与 Hugging Face 权重卡。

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

- 小起草模型猜测、大模型单次批量校验的投机解码机制
- NVFP4 与多档 EXL3 量化 profile，附 KL/BF16 与速度表
- use-profile.sh 脚本完成下载、sha256 校验并启动 8000 端口服务
- /v1/completions 提供 OpenAI 兼容接口，基准报告可自测生成

## 适用场景

- 在 DGX Spark 上自托管大模型推理服务
- 按显存/磁盘预算选择量化档位跑 27B–122B 级模型
- 对齐 OpenAI API 的本地推理接入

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
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 82 --> 110
    line [84, 85, 86, 87, 90, 94, 97, 99, 101, 103, 104, 107, 108]
```

2026-11-23 84 → 2026-12-22 108（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `192c82bf8ac6` · [字段定义](../../DATASET.md)*
