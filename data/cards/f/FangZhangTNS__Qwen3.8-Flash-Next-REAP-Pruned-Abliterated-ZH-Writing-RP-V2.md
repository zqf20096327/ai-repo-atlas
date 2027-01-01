# FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-ZH-Writing-RP-V2

⭐ 11 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-ZH-Writing-RP-V2) · 个人维护 · 中文 README

**面向32-48G家用机的中文写作/RP剪枝量化GGUF模型**

对 Qwen3.8-Flash-Next（每层512专家的MoE模型）做零训练 REAP 专家剪枝至256/192，叠加 abliterated 补丁并量化为 GGUF 发布；主动裁掉代码与非中文专家，按中文写作/RP/世界知识/逻辑四维校准，提供四档量化文件、SHA-256 校验、Strata 与 llama.cpp 启动命令、采样参数及 5 模型×140 题盲评报告。提供魔搭与 Hugging Face 下载渠道，保留 262K 上下文与可选视觉多模态（mmproj）。限制：不面向代码开发与严谨事实检索，知识准确率相对未剪枝锚点有明显折损。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零训练 REAP 剪枝：512 专家裁至 256/192，专家段压缩 50%–62.5%
- 四档 GGUF（IQ3_S/IQ4_XS）覆盖 32G–64G 内存 + 8G–24G 显存组合
- 内嵌修复对话模板，llama.cpp/LM Studio/koboldcpp/Strata 无需外置模板文件
- 保留 262K 上下文与可选视觉 mmproj，附 140 题盲评报告与 SHA-256

## 适用场景

- 本地中文文学写作与长文创作
- SillyTavern 酒馆角色扮演
- 32G/48G 内存家用电脑上零落盘跑大体积 MoE 模型
- 需要去审查、低拒答率的本地对话部署

## 场景标签

`AI 写作` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: 专为家用 32G/48G 电脑本地跑**中文文学写作与酒馆（SillyTavern）角色扮演**打造的去审查、零训练 REAP 专家剪枝与全稠密保护量化发布仓库：**主动砍掉写代码能力与其他语种冗余专家**（`Qwen3.8-Fla
> L9: 与 V1 专注 24G+8G 纯中文写作/RP 不同，**V2 中文轨**按 **写作（35%）> RP（30%）> 世界知识（20%）> 逻辑推理（15%）** 四维均衡校准（独立英文轨见 Qwen3.8-Flash-Next-R
> L54: ## V2 中文轨模型仓库（四档 GGUF，魔搭国内优先 + Hugging Face 同步）

## 星数曲线

```mermaid
xychart-beta
    title "FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-ZH-Writing-RP-V2 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 12
    line [5, 6, 7, 8, 9, 10, 11, 11]
```

2026-12-04 5 → 2027-01-01 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `77c9405012d6` · [字段定义](../../DATASET.md)*
