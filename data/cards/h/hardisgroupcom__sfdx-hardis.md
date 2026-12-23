# hardisgroupcom/sfdx-hardis

⭐ 449 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/hardisgroupcom/sfdx-hardis) · [官网](https://sfdx-hardis.cloudity.com) · 组织维护

**Salesforce DevOps CLI 与 VS Code 工具集，含 CI/CD、备份监控与 AI 文档**

Cloudity 出品的 Salesforce CLI 插件与 VS Code 扩展套件：编排 Salesforce 基础命令与交互式向导，支持 CI/CD 流水线搭建（GitHub/GitLab/Azure/Bitbucket）、每日元数据备份与组织监控（配 Grafana）、AI 生成项目文档，以及基于 AI coding agent 的自动修复。提供三种安装方式：VS Code 扩展（带图形菜单）、Salesforce CLI 插件（sf plugins install）、CI/CD 用的 Docker 镜像（标准版与预装 coding agent CLI 版）。依赖 Node.js、Git 与 Salesforce CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CI/CD 流水线搭建，原生兼容多 Git 平台
- 每日元数据备份与 Grafana 组织监控
- AI 生成项目文档，AI coding agent 自动修复
- 提供标准版与 with-agents 版 Docker 镜像

## 适用场景

- 为 Salesforce 项目搭建完整 CI/CD 流水线
- 定期备份 Salesforce 元数据并监控组织
- 用 AI 自动生成项目文档
- 部署出错时用 AI coding agent 自动修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Sfdx-hardis is a **CLI and visual productivity tools suite for Salesforce**, by **Cloudity** & friends, natively co
> L32: - Generate your **Project Documentation** with AI
> L186: - **With-agents images** (`sfdx-hardis-with-agents`, `sfdx-hardis-ubuntu-with-agents`): Same as standard + coding 

## 星数曲线

```mermaid
xychart-beta
    title "hardisgroupcom/sfdx-hardis 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-23"]
    y-axis "stars" 439 --> 450
    line [440, 441, 442, 445, 446, 447, 448, 449, 449]
```

2026-11-24 440 → 2026-12-23 449（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9772df32bcee` · [字段定义](../../DATASET.md)*
