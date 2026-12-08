# OkbaBenatia/move-openlab-framework

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/OkbaBenatia/move-openlab-framework) · 个人维护

**可持续交通优化实验的可复现框架：含 GUI/CLI**

面向共享出行等交通优化研究的实验框架：将场景准备、方法运行（内置 Exact MILP/HiGHS 与贪心启发式，支持插件方法）、独立验证器复核每个解、指标计算（含 ML 评估与 CO₂）、方法与实验对比、导出与再复现整合为单个版本化实验对象。场景基于 OpenStreetMap 路网，指纹锁定并带校验和；插件在 SHA-256 固定的沙箱运行。提供浏览器 GUI 与 CLI 双入口，支持英文/法文界面，Apache-2.0 许可，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个解由独立验证器复核，结果标记 n of n validated
- 实验可导出为带校验和的证据包并由他人在本地复现（Reproduced 判定）
- 内置 HiGHS Exact MILP 与贪心方法，插件经沙箱与 SHA-256 固定接入
- GUI 与 CLI 共用同一核心，支持 Windows/Linux/macOS 一键安装脚本

## 适用场景

- 在真实路网上做共享出行/交通优化实验并独立验证结果
- 向同行分发实验包供其验证、复现与扩展
- 对比不同优化方法时声明可比性条件
- 为学习型方法做 ML 评估（混淆矩阵、阈值曲线）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L49: MOVE OpenLab turns an optimization study on mobility into a **complete, checkable and shareable experiment**. Prepa
> L71: 6. **Reusable adapters** — problems, solvers, learned methods, datasets and metrics plug in through documented
> L170: |ML evaluation|Confusion matrix, threshold curve and derived measures for learned methods; import of external eval

## 星数曲线

```mermaid
xychart-beta
    title "OkbaBenatia/move-openlab-framework 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `65c700553467` · [字段定义](../../DATASET.md)*
