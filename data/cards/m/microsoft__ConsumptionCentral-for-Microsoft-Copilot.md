# microsoft/ConsumptionCentral-for-Microsoft-Copilot

⭐ 37 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/ConsumptionCentral-for-Microsoft-Copilot) · 组织维护

**企业 FinOps 模板：统计各 Copilot 产品的额度消耗与成本**

微软提供的 Power BI 模板与应用，用于汇总企业内 Microsoft Copilot 相关产品的信用额度消耗与成本，覆盖 Cowork/Work IQ、Copilot Studio、GitHub Copilot 与 Azure AI Foundry 四个产品。提供六标签页的应用与对应的 Power BI 报表两种形态，展示消耗、成本、节省与预测。安装分 Installer（部署到 Microsoft Fabric 或 SharePoint+PAX，每日刷新）与 Manual（本地 CSV/Fabric/Viva Direct 三条报表路径）两类。图形信用 API 为核心数据源，Azure 与目录 API 需单独授权；部分底层导出为 preview，涉及个人数据的 Viva 识别导出需合规审查。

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

- 覆盖四个 Copilot 产品线的信用消耗与成本统计
- 提供应用（六标签页）与 Power BI 报表两种形态
- Installer 路径部署到 Fabric 后每日自动刷新
- 无 Fabric 时支持 SharePoint+PAX 或本地 CSV 路径

## 适用场景

- 按部门与个人拆分统计 Copilot 额度花费
- 做 chargeback 与下一年度成本预测
- 通过仪表盘找出可削减的消耗点

## 场景标签

 · 领域:企业 IT/成本管理（FinOps）

## 证据(README 行号)

> L3: ### Microsoft Copilot credit consumption and cost, as an app or a Power BI report.
> L60: - **The app:** credit consumption, cost, savings and forecast in six tabs.
> L62: - **Four products:** Cowork / Work IQ, Copilot Studio, GitHub Copilot and Azure AI Foundry.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/ConsumptionCentral-for-Microsoft-Copilot 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-27", "2026-12-05", "2026-12-08"]
    y-axis "stars" 28 --> 38
    line [29, 33, 34, 35, 36, 37, 37]
```

2026-11-07 29 → 2026-12-08 37（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `62d1284ca9ff` · [字段定义](../../DATASET.md)*
