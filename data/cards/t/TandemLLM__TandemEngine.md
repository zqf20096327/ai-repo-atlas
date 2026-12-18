# TandemLLM/TandemEngine

⭐ 104 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**在 DGX Spark 上本地运行大模型的推理引擎，提供 OpenAI 兼容 API**

TandemEngine 是面向单台 NVIDIA DGX Spark 的本地推理引擎，通过投机解码机制运行多个开源模型：小起草器猜测后续 token，大模型一次批量校验，输出的文本与普通贪心解码一致。模型权重以 NVFP4 与多档 EXL3 量化档位提供，配置脚本下载权重并校验 sha256，在 8000 端口启动服务；配套 TandemApp 提供聊天界面，处于 beta。每个发布附带基准报告，可用一条命令为自有 GPU 生成。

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

- 投机解码：起草器猜 token、大模型单次批量校验，错误猜测不影响输出
- 支持 NVFP4 与六档 EXL3 量化档位，附 KL 对 BF16 数值表
- OpenAI 兼容 /v1/completions 接口，权重下载自动校验 sha256
- 每个发布附带基准报告，一条命令可为自有 GPU 复现

## 适用场景

- 在 DGX Spark 上自托管运行 Qwen、Nemotron 等开源模型
- 通过 OpenAI 兼容 API 在本地接入现有应用
- 按显存与质量需求选择不同量化档位部署
- 生成自有硬件上的解码速度基准报告

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo
> L38: Every file below is public on Hugging Face. The Setup Guide, or `ops/use-profile.sh <profile>` from a shell, downlo

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 80 --> 106
    line [82, 84, 85, 86, 87, 90, 94, 97, 99, 101, 103, 104, 104]
```

2026-11-19 82 → 2026-12-18 104（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `29149d07daae` · [字段定义](../../DATASET.md)*
