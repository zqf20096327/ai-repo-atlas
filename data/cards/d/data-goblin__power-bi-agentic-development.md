# data-goblin/power-bi-agentic-development

⭐ 1,147 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/data-goblin/power-bi-agentic-development) · [官网](https://data-goblins.com) · 个人维护

**为 Claude Code/Copilot 提供 Power BI 技能的插件市场**

一个 Anthropic 格式的插件市场仓库（根目录为 marketplace.json，含多个子插件），为编码 agent 提供 Power BI 与 Microsoft Fabric 领域的 skills、subagents 与 hooks，覆盖语义模型、DAX、TMDL、PBIR/PBIP、Tabular Editor、分页报表与自定义视觉对象等主题。安装方式是通过 Claude Code 或 Copilot CLI 的 plugin 命令注册市场并按需安装子插件；hooks 为确定性校验（配置文件可逐项关闭）。处于每周发布的活跃开发期，版本区间 26.26–26.38 为声明的破坏性过渡，建议需要旧结构时锁定 26.25 或更早版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 tabular-editor、pbi-desktop、pbip 等多个按主题划分的插件
- Hooks 在工具调用后做确定性文件校验（TMDL/PBIR/C# 脚本编译等），可经 config.yaml 逐项禁用
- 同一份市场清单同时兼容 Claude Code 与 Copilot CLI（agent 文件用 *.agent.md 双后缀）
- 每周发布，声明 26.26–26.38 为破坏性过渡区间

## 适用场景

- 让 Claude Code 在 PBIP 项目中按最佳实践编写和校验 TMDL/DAX
- 用 Tabular Editor CLI 与 BPA 规则做语义模型自动化检查
- 在 Power BI Desktop 中追踪并捕获报表视觉对象发出的 DAX 查询

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Teach AI agents like Claude Code or GitHub Copilot Power BI and Microsoft Fabric
> L26: - A *marketplace* hosts *plugins* that you can install. Plugins are a collection of resources that help coding agen
> L127: The repo contains skills, agents, and hooks.

## 星数曲线

```mermaid
xychart-beta
    title "data-goblin/power-bi-agentic-development 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1120 --> 1149
    line [1122, 1123, 1125, 1126, 1128, 1129, 1130, 1131, 1133, 1135, 1136, 1137, 1138, 1141, 1143, 1144, 1146, 1147, 1147]
```

2026-12-04 1,122 → 2027-01-02 1,147（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1b1829bed442` · [字段定义](../../DATASET.md)*
