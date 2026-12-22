# akaion-ai/annona

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/akaion-ai/annona) · [官网](https://akaion-ai.github.io/annona/) · 组织维护

**给部署 AI agent 的组织：按策略决定每步推理/工具在哪运行并留审计记录**

Annona 是一个本地运行的保护执行内核：作为守护进程安装在数据所在环境中，对 agent 每一步推理与工具调用做放置决策（本地 GPU、欧盟租户或前沿 API），由运行时强制执行并写入可验证的账本。默认全部本地，策略默认拒绝，不可用时步骤被挂起而非降级；转录一旦触及受限材料即保持受限。支持 Tauri 桌面应用、CLI 与容器部署，提供带管辖域钉定（pins: local）的技能系统，兼容 Anthropic Agent Skills 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步推理与工具调用的放置是策略决策，运行时强制并可事后审计
- fail-closed：无许可底座时步骤挂起，failover 不改变司法管辖
- 支持 Anthropic Agent Skills 格式并增加 pins: local 管辖域钉定字段
- 默认本地运行、策略默认拒绝、无互联网监听端口

## 适用场景

- 处理客户敏感文件的 agent 需保证步骤在本地 GPU 执行并留有记录
- 同一 agent 代码对不同数据类别自动选择不同执行位置
- 引入 Claude 技能时要求其强制在本机运行以防供应链外流

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### The sovereign execution kernel for AI agents
> L42: **Annona is the office.** It is a daemon you install where your data already
> L44: allowed to execute, enforces the decision, and writes it down.

## 星数曲线

```mermaid
xychart-beta
    title "akaion-ai/annona 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-18", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-23 20 → 2026-12-22 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0dab46874ce5` · [字段定义](../../DATASET.md)*
