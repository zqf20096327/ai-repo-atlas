# HongnanLin/DL-Lean

⭐ 3 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/HongnanLin/DL-Lean) · 个人维护 · 中文 README

**面向研究者的深度学习结果证据核验工具库**

DL-Lean 以 Python 库与 CLI（atlas-dl-lean）形式运行：输入答案键与两份预测文件，按 ID 匹配样本并重算分数，统计同一批样本上的得分升降与 decision flips；还提供训练轨迹检查、评测尝试记录、多重比较校正（sign-flip / Holm）以及论文声明到证据的链接。核心依赖 Python 3.10+ 与 NumPy，本地 CPU 运行。自述在 QVHighlights、GSM8K 上做过与参考报告对齐的验证，且不依赖 Lean 证明助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 ID 匹配样本重算分数，统计 decision flips 与得失
- 18 个可复放检查（registry 列出），覆盖数值检查、训练轨迹、数据泄露与分组统计
- 记录评测尝试并做多重比较校正（Holm-adjusted p）
- 论文声明到证据输入的可追溯链接（claims / cold-audit-pack）

## 适用场景

- 复现/复核论文表格中两个模型分数差异的来源
- 排查评测集重叠、捷径学习或分母不一致导致的分数异常
- 审计开发集结果是否被选择性选入主结果
- 为论文中的声明建立可核验的证据链

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L11: **DL-Lean checks the evidence behind a deep learning result.** Give it an answer key and two prediction files. It m
> L76: |Did the implementation change the math?|Numerical checks · `eq-check`, `grad-check`, `property-check`|
> L82: `atlas-dl-lean registry` lists 18 replay checks and their ordered inputs. The panel example shows why eight success

## 星数曲线

```mermaid
xychart-beta
    title "HongnanLin/DL-Lean 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7c61648e5c22` · [字段定义](../../DATASET.md)*
