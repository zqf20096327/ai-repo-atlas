# TandemLLM/TandemEngine

⭐ 112 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/TandemLLM/TandemEngine) · [官网](https://tandemengine.0xbakeer.com) · 个人维护

**面向 DGX Spark 的本地推理引擎，投机解码加速并暴露 OpenAI 兼容 API**

TandemLLM 项目的推理引擎，面向单台 NVIDIA DGX Spark，通过 OpenAI 兼容的 /v1/completions 端点提供文本生成。机制为投机解码：小型 drafter 模型猜测后续 token，大模型一次批量校验，猜错的 token 由模型自身补上，输出与纯 greedy 解码一致。支持 NVFP4 与 EXL3 量化格式的多款开源模型（Qwen、LFM2.5、Nemotron、Ornith 等），用 use-profile.sh 脚本下载权重、校验 sha256 并在 8000 端口启动引擎；聊天应用 TandemApp 另行提供且处于 beta。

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

- 投机解码：drafter 猜测、大模型单遍批量校验，输出等同纯 greedy 解码
- 支持 NVFP4 与六档 EXL3 量化，权重公开于 Hugging Face，无需 token 下载
- OpenAI 兼容 /v1/completions 端点，三条命令完成新机部署
- 每版附基准报告，可用一条命令在自有 GPU 上复现

## 适用场景

- 在 DGX Spark 上自托管本地大模型推理服务
- 以 OpenAI 兼容 API 接入现有应用调用本地模型
- 按显存预算选择不同量化档位运行 27B–122B 模型
- 复现官方基准报告以评估自有硬件上的解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `f3445bc4a29e` · [字段定义](../../DATASET.md)*
