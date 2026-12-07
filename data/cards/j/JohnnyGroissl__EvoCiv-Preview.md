# JohnnyGroissl/EvoCiv-Preview

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/JohnnyGroissl/EvoCiv-Preview) · 个人维护

**Apple Silicon 本地小语言模型实验研究平台**

结合 SwiftUI macOS 原生应用与 MLX 研究引擎的实验平台，在本地运行推理、LoRA 适配器训练与受控评估。界面将研究组织为模拟校园，含五个持久研究角色、顾问议会与实验/模型谱系记录；通过固定基线对比、保留种子与检查点清单、保存原始证据来支持可复现性。当前为社区预览的源码发布，非云服务，README 明确未证明自主递归自我改进或广泛能力提升；硬件需 Apple Silicon Mac 与至少 10 GB 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MLX 本地 LoRA 适配器训练与推理
- 固定基线与保留任务集的受控评估（含 GSM8K、ARC-Easy 固定子集）
- 保留种子、模型修订、报告与检查点清单的可复现设计
- 五个持久研究角色与顾问议会推荐协议的界面组织

## 适用场景

- 在小语言模型上运行受控训练与评估实验
- 对比不同训练配方（worked reasoning vs answer-only）的效果
- 在本地保留完整证据链以复现或审查实验结果

## 场景标签

`微调` `模型评测` `推理引擎` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L11: EvoCiv is an experimental platform for investigating that question. It combines a native SwiftUI macOS app with an 
> L28: |Real model training|Train LoRA adapters with MLX, compare alternative training recipes and inspect saved candidate
> L185: and cooperative stop. Local model workers use MLX on Apple Silicon. Reports

## 星数曲线

```mermaid
xychart-beta
    title "JohnnyGroissl/EvoCiv-Preview 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bb00cb47b4cd` · [字段定义](../../DATASET.md)*
