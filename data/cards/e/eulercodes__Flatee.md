# eulercodes/Flatee

⭐ 6 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/eulercodes/Flatee) · [官网](https://eulercodes.github.io/Flatee/) · 个人维护

**把 3D 曲面展平为 3/4 边服装裁片的 Python 工具**

Flatee 读取 STL、OBJ、STEP 等网格模型，按曲率热图划分面板，用 LSCM 与 ARAP 展平，输出每片 3 或 4 边、最窄不小于 30 mm 的裁片，并生成 pattern.json、SVG、平铺 PDF、DXF、排料图等文件。工作流含缝份、布纹、对位记号、省道、镜像对称与织物预设。提供 CLI、本地/在线 web viewer（可回缝成 3D 并编辑分片），以及 skills/flatee/SKILL.md 形式的 AI agent 技能，供 agent 调 analyze/suggest/apply 流程做切割决策。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 曲率热图驱动的自动分片，LSCM+ARAP 展平并检查拉伸上限
- 输出 SVG/平铺 PDF/DXF/排料，含缝份、布纹、对位记号与胶粘 tab
- web viewer 以滑杆将裁片缝回 3D，可绘制分片线并导出 plan.json
- SKILL.md agent 技能：analyze→suggest→apply 的可测候选切割流程

## 适用场景

- 把 STL/OBJ/STEP 模型转成可打印缝制的服装纸样
- 用 viewer 检查裁片并手动调整分片后重新应用
- 让 AI agent 在规则约束下提出并验证切割方案

## 场景标签

 · 领域:时尚科技/几何处理

## 证据(README 行号)

> L7: **Flatee** turns a 3D surface into flat garment pattern pieces. Every piece has **3 or 4 sides**, flat areas stay as
> L95: ## AI agent skill
> L97: `skills/flatee/SKILL.md` lets an agent make the cutting decisions under the same rules:

## 星数曲线

```mermaid
xychart-beta
    title "eulercodes/Flatee 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-21 4 → 2026-12-30 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5376877ffdea` · [字段定义](../../DATASET.md)*
