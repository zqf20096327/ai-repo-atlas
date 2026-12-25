# Huskyauto/VisionClaw-Agent-Public-Release

⭐ 26 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Huskyauto/VisionClaw-Agent-Public-Release) · [官网](https://agenticcorporation.net) · 个人维护

**自托管多租户 AI agent 工作区：自带密钥运行多角色代理**

一个自托管的多租户 AI agent 工作区，按描述提供 18 种 persona、429 个工具、68 个技能、152 项能力与多模型路由；采用 BYO-keys 模式由使用者自备模型密钥。可见 README 为按日期滚动更新的源码发布说明（R137–R139+sec），内容涵盖后台任务调度、provider 故障切换、零数据保留决策、权限回归测试、Drive 认证上传、花费通知与沙箱预览等机制。仓库明确声明只导出脱敏源码，不含凭据、私有记录与运行时状态；源码推送不等于应用部署。安装与部署细节在仓库其他文档中提供。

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

- 多租户 agent 工作区，自托管、BYO-keys 模式
- 模型路由含故障切换、限速与零数据保留决策引擎
- 提供 Pass@k/Pass^k 重复运行评估与权限回归测试
- 源码快照排除凭据、客户上传与运行时状态

## 适用场景

- 自托管一套多租户 agent 工作区供团队使用
- 用自带 API 密钥路由多个模型并控制花费
- 对 agent 的工具调用与权限行为做回归评估

## 场景标签

`模型网关` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # VisionClaw Agent
> L31: - **December 12 routing, zero-retention decisions & reliability gates:**
> L67:  exports eligible sanitized source only—not private records, customer uploads,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `659ee89d9c8d` · [字段定义](../../DATASET.md)*
