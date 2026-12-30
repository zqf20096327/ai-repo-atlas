# casoukmilert/strata

⭐ 375 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/casoukmilert/strata) · [官网](https://casoukmilert.github.io/strata/) · 个人维护

**在消费级硬件上一键运行大模型的本地推理工具**

Strata 面向想在本地运行高参数模型的桌面用户，提供 Windows/Linux/Mac 一键安装。核心机制为分层执行运行时：自适应权重流式在主机内存与显存之间调度层驻留，量化 KV-cache 压缩控制长上下文的显存峰值，启动前执行自动分配诊断。通过 git clone 源码并以 python -m strata 运行；README 另含自测的 VRAM 适配检查表与 30 秒快速自检命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键安装，支持 Windows/Linux/Mac
- 分层执行运行时：权重在 DRAM 与显存间流式调度
- 量化 KV-cache 压缩控制长上下文显存占用
- 推理前运行自动 GPU 显存预算诊断

## 适用场景

- 在没有大显存的消费级显卡上本地运行大模型
- 不想手动配置推理环境，希望一键安装即用
- 长上下文推理时控制显存峰值

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Big AI models on any consumer hardware — one-click install for Windows / Linux / Mac**
> L18: Across everyday desktop graphics cards with tight memory ceilings, high-parameter neural networks run locally throu

## 星数曲线

```mermaid
xychart-beta
    title "casoukmilert/strata 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 192 --> 391
    line [208, 294, 293, 373, 375, 375]
```

2026-12-23 208 → 2026-12-30 375（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0011edad7c76` · [字段定义](../../DATASET.md)*
