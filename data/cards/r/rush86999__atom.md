# rush86999/atom

⭐ 914 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/rush86999/atom) · [官网](https://github.com/rush86999/atom/blob/main/docs/getting_started/quick-start.md) · 个人维护

**给运营团队的自托管 AI 员工与工作流自动化平台**

Atom 是一个自托管的开源工作区，用于将需要业务上下文、人工审批与审计记录的工作交给 agent 处理。核心机制包括：把业务规则、字段映射与修正保存为可复用的训练课程（lessons），运行时注入 agent；对产出进行来源与计算核查；通过权限、策略与人工检查点控制哪些操作需审批。内置本地样例（读取 CSV 按定价规则生成 Word 报价单）可在无模型、无 API key 下离线完成；需 Git、Python 3.11–3.13、Node.js 20.9+ 与 npm，通过 make 命令安装运行，单租户部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练课程机制：规则、修正与文档指令可保存复用
- 人工审批与权限检查点，含来源与计算的产出核查
- 本地样例无需生成式模型或 API key 即可离线运行
- 支持接入自选模型提供商或本地模型（Ollama）

## 适用场景

- 让 agent 按教学规则准备销售报价单并人工复核
- 按主题路由客服请求或发票问题并审查运行回执
- 缺少信息时挂起任务，信息到达后恢复继续执行
- 用 Canvas 小应用搭建数据录入等重复性小工具

## 场景标签

`工作流自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Atom — Self-hosted AI agents for business workflows
> L5: Atom is an open-source workspace for operations teams and developers automating
> L17: **Get a completed quote without a generative AI model, API key, or connected

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-10", "2026-12-14"]
    y-axis "stars" 911 --> 916
    line [915, 914, 913, 912, 913, 914, 914]
```

2026-11-15 915 → 2026-12-14 914（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `880cfffb20fc` · [字段定义](../../DATASET.md)*
