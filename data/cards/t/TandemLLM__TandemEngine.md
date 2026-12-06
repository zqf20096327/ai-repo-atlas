# TandemLLM/TandemEngine

⭐ 97 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**DGX Spark 本地推理引擎，草稿自验证并以 OpenAI 兼容 API 提供服务**

面向单台 NVIDIA DGX Spark 的本地推理引擎，通过投机解码机制工作：小草稿模型猜测后续 token，大模型一次批量校验，输出与朴素 greedy 解码一致（除文档记录的 ulp 例外情形）。提供 OpenAI 兼容 API（/v1/completions），配套 profile 脚本下载权重、校验 sha256 并在 8000 端口启动服务。支持 Qwen3.8-27B、LFM2.5-24B-A2B、Nemotron 系列、Ornith-1.5、Flint 等模型的 NVFP4/EXL3 量化配置，附各版本基准报告；同一时刻仅服务一个模型，聊天层 TandemApp 处于 beta。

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

- 投机解码：小草稿模型出 token，大模型一次校验，错误猜测由模型自补
- OpenAI 兼容 API（/v1/completions），附可复现的基准报告生成命令
- NVFP4 与六档 EXL3 量化 profile，权重公开于 Hugging Face，下载无需 token
- profile 脚本自动下载、sha256 校验并启动服务

## 适用场景

- 在 DGX Spark 上本地运行 27B–122B 级量化模型并经 API 调用
- 为自建 GPU 环境生成同口径的推理速度基准报告
- 对比不同 EXL3 量化档位的速度与 KL 偏差以选择部署配置

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 81 --> 98
    line [82, 84, 85, 86, 87, 90, 94, 97]
```

2026-11-19 82 → 2026-12-06 97（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `345172aec6fb` · [字段定义](../../DATASET.md)*
