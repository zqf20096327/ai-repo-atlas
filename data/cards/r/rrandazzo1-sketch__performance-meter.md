# rrandazzo1-sketch/performance-meter

⭐ 9 · Java · 推送 2026-12-22 · [GitHub](https://github.com/rrandazzo1-sketch/performance-meter) · 个人维护

**给企业做数字平衡计分卡 KPI 测量与 12 个月预测的工具**

基于数字平衡计分卡方法（源自一篇以意大利不干胶标签企业为案例的论文）的企业绩效测量应用：加载资产负债、运营指标与客户调查后，可计算 4 个视角共 39 个 KPI（含公式、红绿灯与目标达成度），对 EBITDA margin、ROS、营收增长做 12 个月预测并给出 Shapley 驱动因子分解与 P10–P90 区间，另提供 What-If 模拟与分阶段行动建议。技术栈为 Java/Spring Boot 后端、Next.js 前端、ONNX 推理；提供 Windows 可执行包、Docker 与源码开发三种运行方式。预测模型在合成数据面板上训练，README 明确说明结果为方向性而非精确估计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 视角 39 KPI 计算，含红绿灯与目标达成度
- 12 个月预测带 P10–P90 区间与 Shapley 驱动因子分解
- What-If 模拟与按 roadmap 阶段排序的行动建议
- Windows 可执行包内含精简 Java 与 Node 运行时，无需单独安装

## 适用场景

- 制造类企业按平衡计分卡测量数字化绩效
- 导入财务与运营 CSV 后查看 12 个月预测及其驱动因子
- 用 What-If 模拟评估 CRM 采纳等举措的连锁影响

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: - **prevede** EBITDA margin, ROS e crescita dei ricavi a 12 mesi, con intervallo P10–P90 e la quota di ogni driver (
> L30: |`ml/`|Generatore del dataset, training, export ONNX, `model_card.json` con le metriche|
> L71: Requisiti: **JDK 21** (`winget install EclipseAdoptium.Temurin.21.JDK`) e **Node.js 20+**.

## 星数曲线

```mermaid
xychart-beta
    title "rrandazzo1-sketch/performance-meter 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-23 9 → 2026-12-26 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b2856deaa022` · [字段定义](../../DATASET.md)*
