# JashicTM/qwen38-flash-next-7900xt

⭐ 3 · Shell · MIT · 推送 2026-11-01 · [GitHub](https://github.com/JashicTM/qwen38-flash-next-7900xt) · 个人维护

**在单张 20GB 7900 XT 上运行 Qwen MoE 模型的实测配方**

一份针对单张 RX 7900 XT（gfx1100, 20 GB）运行 Qwen3.8-Flash-Next 的可复现操作记录：给出 Avalon（llama.cpp fork）与 Strata（CPU/GPU 分层）两条路径的构建步骤、权重重打包流程、启动参数与实测 prefill/decode 数据，并记录 ROCm 版本选择（7.2.4 优于 7.10a）等关键坑。作者明确声明这是一次快照式配置，非受支持的发行版；权重与引擎源码均来自上游仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两条可运行路径：Avalon（llama.cpp fork）与 Strata（CPU/GPU 分层），附对比数据
- 实测 ROCm 7.2.4 相比 7.10a prefill 提升约 1.8 倍
- 包含权重重打包（pack-experts.py）与上下文 262144 tokens 的完整参数
- 所有数字标注测试日期与硬件环境，pinned commit 可复现

## 适用场景

- 在单张 RDNA3 消费级显卡上本地运行大型 MoE 模型
- 为 7900 XT 选择并构建合适的 ROCm 工具链与推理引擎
- 在 VRAM 有限时用 CPU/GPU 分层方案加载大权重

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Two ways to serve a large Qwen MoE model on a single 20 GB RDNA3 card.
> L151: A snapshot of one working setup, not a supported distribution. Pinned commits and dated numbers. If upstream has m

## 星数曲线

```mermaid
xychart-beta
    title "JashicTM/qwen38-flash-next-7900xt 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c0c2cfb2edcf` · [字段定义](../../DATASET.md)*
