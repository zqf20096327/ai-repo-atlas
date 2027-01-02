# TandemLLM/TandemEngine

⭐ 112 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎，投机解码加速并通过 OpenAI 兼容 API 提供服务**

TandemEngine 是 TandemLLM 项目中运行于单台 NVIDIA DGX Spark 的推理引擎（应用层为 TandemApp）。机制：小型 drafter 模型猜测后续 token，主模型一次批量校验全部猜测，首个不一致处由主模型补入自身 token，输出为纯贪心解码文本（一处 ulp 舍入例外有文档说明）。支持 NVFP4 与六档 EXL3 量化配置，通过 use-profile.sh 脚本下载权重（sha256 校验）并在 8000 端口启动服务；提供基准报告生成命令。同一时刻只服务一个模型；Bolt/Super VL 的视觉塔尚未提供。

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

- 投机解码：drafter 猜测、主模型一次批量校验，猜测命中即得免费 token
- OpenAI 兼容 API（/v1/completions），单请求与批量基准数据随发布版公布
- NVFP4/EXL3 多档量化 profile，脚本自动下载权重并做 sha256 校验
- 一条命令可为自有 GPU 与模型生成基准报告页

## 适用场景

- 在 DGX Spark 上自托管 Qwen3.8、LFM2.5、Nemotron 等模型的本地推理服务
- 需要 OpenAI 兼容接口接入本地模型的开发工作流
- 对比不同量化档位在自有硬件上的速度与 KL 偏差

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L22: TandemEngine is TandemLLM's inference engine for one NVIDIA DGX Spark; the app (chat, models, fleet) is TandemApp. 
> L28: TandemLLM is a working name, and it says how the engine works. Small drafters guess the next tokens, and the big mo
> L24: We measure the engine's speed on raw `/v1/completions`, one request and 8 at once, with the chat layer out of the w

## 星数曲线

```mermaid
xychart-beta
    title "TandemLLM/TandemEngine 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 88 --> 114
    line [90, 94, 97, 99, 101, 103, 104, 107, 108, 109, 110, 111, 112, 112]
```

2026-12-03 90 → 2027-01-02 112（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `67dfead81381` · [字段定义](../../DATASET.md)*
