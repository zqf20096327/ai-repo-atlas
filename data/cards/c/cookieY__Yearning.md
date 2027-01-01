# cookieY/Yearning

⭐ 9,002 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/cookieY/Yearning) · [官网](https://v4.yearning.io/) · 组织维护 · 中文 README

**面向 DBA 与平台团队的 AI SQL 审核与数据库变更治理平台**

Yearning v4 是以 Go 单二进制加 React 前端、PostgreSQL 元数据平面构建的 SQL 审核与数据库变更治理平台，面向 MySQL、PostgreSQL、TiDB、OceanBase、PolarDB。核心机制：确定性+AI 两阶段提交前检查（SQL 指纹折叠、内存匿名化、fail-closed 断言）、提交时加密冻结的多级审批、内置 gh-ost 在线 DDL、无 binlog 的跨引擎 before-image 回滚、受控只读查询与列脱敏、Top SQL 诊断与 NL-to-SQL 助手。提供在线沙箱演示与官方文档，企业许可经邮件联系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零泄漏 AI SQL 预检：语句指纹折叠、字面量与标识符匿名化，含不可绕过提交门
- 本地自托管模型经 vLLM/Ollama 的 san 通道接入，附带开源私有模型 Vigil-4B
- 提交时密码学冻结多级审批与 AES-256-GCM 加密 SQL 水印披露
- 内置 in-process gh-ost 与跨引擎回滚、受控只读查询与列脱敏

## 适用场景

- DBA 对生产库 DDL/DML 变更做审核、审批与执行管控
- 平台团队标准化数据库 CI/CD 流程
- 给开发者与分析师自助发放受控只读查询权限并脱敏
- 内网私有化部署模型完成 SQL 审核避免数据外发

## 场景标签

`代码审查` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **AI-Powered Database Change Governance & SQL Review Platform**
> L51: **Yearning v4** is a ground-up architectural rebuild of the open-source Yearning SQL audit and database governance 
> L100:  - **`san` Track (Local Self-Hosted Models via vLLM / Ollama)**: Compact Raw-SQL Native prompts on internal RFC191

## 星数曲线

```mermaid
xychart-beta
    title "cookieY/Yearning 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8982 --> 9003
    line [8984, 8986, 8984, 8983, 8985, 8986, 8987, 8990, 8991, 8990, 8993, 8992, 8996, 8997, 8998, 8999, 9002]
```

2026-12-02 8,984 → 2027-01-01 9,002（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f08a59780681` · [字段定义](../../DATASET.md)*
