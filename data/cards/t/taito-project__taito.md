# taito-project/taito

⭐ 13 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/taito-project/taito) · [官网](https://taito-project.eu) · 组织维护

**面向 AI 技能/Agent 的 OCI 包管理器**

用 Go 编写的包管理器 CLI，将多个 AI skill/agent 及其依赖打包为 OCI artifact（bundle），通过 taito CLI 安装、列表、更新与卸载，并可检测 OCI registry 中的 bundle 更新。针对企业环境设计，强调技能内容的可见性与组织内共享，复用组织内已有标准 OCI registry，无需自建基础设施。打包经由 taito.spec 规范文件（v0.1.0）定义元数据，可从 GitHub 安装技能。安装方式含安装脚本、go install、npm、预编译二进制与 deb/rpm/apk 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 skills/agents 及依赖打包为标准 OCI artifact（bundle）
- 支持从 OCI registry 检测并更新已安装技能包
- 复用组织内已有标准 OCI registry，无需额外基础设施
- taito.spec（v0.1.0）规范文件定义技能/agent 元数据

## 适用场景

- 为企业内部统一分发和版本管理 AI 技能包
- 把多个技能打包成 frontend/devops 这类场景 bundle 分享
- 从 GitHub 安装他人发布的技能并保持更新

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: `taito` is a packaging manager for AI skills/agents.
> L16: taito aims to be a standard way of packaging multiple skills and there dependencies into OCI artifacts, so called `

## 星数曲线

```mermaid
xychart-beta
    title "taito-project/taito 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `adc45dcc79f6` · [字段定义](../../DATASET.md)*
