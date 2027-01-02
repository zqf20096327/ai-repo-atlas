# qwestive-dev/Memesis

⭐ 12 · Python · 推送 2027-01-01 · [GitHub](https://github.com/qwestive-dev/Memesis) · 个人维护

**用遗传算法进化 ASCII 机器人梗图的 LLM 幽默实验框架**

Memesis 维护一个 Mimbo（ASCII 机器人梗图）种群：按适应度评分、选出冠军并繁殖下一代，支持岛屿迁移、多种群并行（Multiverse）、基因组指纹与谱系追踪。本地搜索无第三方运行时依赖、不联网；可导出 CSV 时间线、Mermaid 族谱、SVG 画廊，并用种子重放校验历史实验。可选将 chat-completions 端点接入作为创建者/评委模型，支持多模型投票与 Elo 对战记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遗传算法驱动的 ASCII 梗图进化（100 代 701 候选的记录实验）
- 种子重放机制逐代核验候选、评分与选择决策
- 多模型评委面板投票与 head-to-head Elo 计算
- 基因组指纹、谱系追踪与 Mermaid 族谱导出

## 适用场景

- 运行进化算法实验并复现校验结果
- 把本地 chat-completions 端点接入作为梗图评委或创建者
- 对比不同搜索策略与迁移策略的适应度表现

## 场景标签

`AI 写作` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Mimbo is a tiny ASCII robot in an experiment about machine humor. Memesis keeps a
> L102: Point Memesis at an available chat-completions endpoint. The creator receives

## 星数曲线

```mermaid
xychart-beta
    title "qwestive-dev/Memesis 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-30 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `02507ff512ca` · [字段定义](../../DATASET.md)*
