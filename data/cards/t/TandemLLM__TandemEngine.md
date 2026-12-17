# TandemLLM/TandemEngine

⭐ 104 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎：草拟-自验证解码，OpenAI 兼容 API**

TandemEngine 是 TandemLLM 面向单台 NVIDIA DGX Spark 的推理引擎，通过草稿模型猜测 token、大模型一次批量验证的投机解码机制生成文本，输出文本与普通贪心解码一致；对外暴露 OpenAI 兼容的 /v1/completions 接口。支持 Qwen3.8-27B、LFM2.5-24B-A2B、Nemotron 3.5 系列等多款模型的 NVFP4/EXL3 量化权重，按 profile 通过 use-profile.sh 下载权重（sha256 校验）并启动服务于 8000 端口。聊天应用 TandemApp 为独立部分且处于 beta。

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

- 草拟-批量验证的投机解码，输出与贪心解码一致（ulp 例外有文档说明）
- OpenAI 兼容 /v1/completions 接口，单请求与并发基准随版本发布
- 多模型 NVFP4/EXL3 量化 profile，含 KL 与速度表，权重 sha256 校验下载
- 每个版本附基准报告页，可用一条命令为自己的 GPU 复现

## 适用场景

- 在 DGX Spark 上本地运行 27B–122B 级量化模型
- 需要 OpenAI 兼容接口接入本地推理服务
- 为编辑/补全等任务获得更快的贪心解码吞吐

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo
> L24: We measure the engine's speed on raw `/v1/completions`, one request and 8 at once, with the chat layer out of the w

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 80 --> 106
    line [82, 84, 85, 86, 87, 90, 94, 97, 99, 101, 103, 104, 104]
```

2026-11-19 82 → 2026-12-17 104（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8a10bd8b8a79` · [字段定义](../../DATASET.md)*
