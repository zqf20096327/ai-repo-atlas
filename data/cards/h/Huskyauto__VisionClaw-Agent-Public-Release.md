# Huskyauto/VisionClaw-Agent-Public-Release

⭐ 26 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Huskyauto/VisionClaw-Agent-Public-Release) · [官网](https://agenticcorporation.net) · 个人维护

**多租户自托管 AI agent 工作区：接自有 API key 运行多智能体**

自托管（self-hosted）、自带密钥（BYO-keys）的多租户 AI agent 工作区，README 声明包含 18 个角色、429 个工具、68 个技能、104 个核心模型声明等平台能力，并覆盖路由、预算断路器、权限检查点、密钥验证与零数据保留决策等机制。仓库导出脱敏后的源码，明确声明源码推送不等于应用部署或平台认证；文档为按日期递增的更新日志式记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户 + 自托管 + BYO-keys 的 agent 工作区
- 声明 18 personas / 429 tools / 68 skills / 104 core AI models
- 内置预算断路器、consequential-action 检查点与 fail-closed 权限机制
- 仓库仅导出脱敏源码，不含客户数据与凭据

## 适用场景

- 自托管一套多租户 agent 工作区并接入自己的模型 API key
- 需要多角色 agent 与工具编排的团队协作场景
- 对 agent 支出、权限与敏感操作检查点有管控需求的部署

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # VisionClaw Agent
> L41:  summary. This repository exports eligible sanitized source only—not private

## 星数曲线

```mermaid
xychart-beta
    title "Huskyauto/VisionClaw-Agent-Public-Release 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-26 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `d388bff101f7` · [字段定义](../../DATASET.md)*
