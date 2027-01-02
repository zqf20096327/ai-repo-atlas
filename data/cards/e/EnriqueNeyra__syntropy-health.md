# EnriqueNeyra/syntropy-health

⭐ 22 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/EnriqueNeyra/syntropy-health) · [官网](https://health.syntropylabs.io/) · 个人维护

**自托管个人健康档案：聚合各处医疗与穿戴数据**

自托管的个人健康记录应用：通过既有登录接入 MyChart/Oracle Health/athenahealth/healow 等患者门户与 Apple Health、Oura、WHOOP、Garmin，并支持导入化验报告、影像等文件；将多年的化验、睡眠、训练数据汇总在同一界面查看，可对记录提问、打印就诊摘要、导出 FHIR 或 CSV。数据 AES-256 加密存于本机，AI 功能可选且只读；Mac/Windows 提供安装包，Linux 提供脚本与 Docker 部署，另含 iPhone 应用与 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合患者门户、Apple Health、Oura、WHOOP、Garmin 数据于本机
- 记录 AES-256 加密，无需注册账号
- AI 为可选功能，仅读取不可更改记录，可用本地模型
- 支持导出 FHIR/CSV 与定时备份

## 适用场景

- 把多家医院的化验结果汇总到一张图上查看
- 在自己电脑上私有地管理穿戴设备的睡眠与训练数据
- 就诊前打印健康摘要或导出完整档案

## 场景标签

 · 领域:健康/医疗数据管理

## 证据(README 行号)

> L3: **All your health data in one place, on your own computer.**
> L22:  Patient portals: MyChart, Oracle Health, athenahealth and healow. Phone and wearables: Apple Health, Oura, WHOOP a
> L50: - **AI is optional.** It can read your records but never change them. With a model on your own computer, nothing le

## 星数曲线

```mermaid
xychart-beta
    title "EnriqueNeyra/syntropy-health 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 23
    line [13, 14, 15, 16, 17, 18, 19, 21, 22, 22]
```

2026-12-14 13 → 2027-01-02 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `465cf4efd938` · [字段定义](../../DATASET.md)*
