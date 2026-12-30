# reconifyhq/reconify

⭐ 13 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/reconifyhq/reconify) · [官网](https://docs.reconifyhq.com/cli) · 组织维护

**给财务与 AI agent 用的确定性对账 CLI 与库**

Go 语言编写的开源 CLI 与库，用于核对来自银行、支付服务商、账本与电子表格的财务记录。机制：归一化不同系统的数据行，按显式规则匹配交易，输出精确匹配、单边缺失、金额/时间差异、重复组及一对多/多到多分组结算等例外的证据。支持 CSV/JSON/NDJSON/XLSX 与 OFX、camt.053、MT940 对账单格式；运行时无网络调用，另提供 agent skills 安装包与 MCP 工具供编码 agent 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则匹配：精确匹配、缺失、金额/时间差、重复组、一对多/多对多分组结算
- 读取 CSV、JSON、NDJSON、XLSX/XLSM 及 OFX、ISO 20022 camt.053、MT940 对账单
- 运行时零网络调用，容器镜像可 --network none 运行
- 提供 agent skills（npx @reconifyhq/skills）与 MCP 工具接入编码 agent

## 适用场景

- 核对账本与支付服务商之间的交易记录
- 排查对账例外：缺失、金额差异与重复入账
- 在 CI 或离线环境运行确定性对账任务
- 让编码 agent 按安装的技能工作流执行对账

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Reconify is an open-source Go CLI and library for reconciling financial records from banks, payment service provider
> L130: If you are driving Reconify from a coding agent, install the guided workflows too:

## 星数曲线

```mermaid
xychart-beta
    title "reconifyhq/reconify 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-01 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ee10c7adcc1` · [字段定义](../../DATASET.md)*
