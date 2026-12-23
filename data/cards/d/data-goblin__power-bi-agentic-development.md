# data-goblin/power-bi-agentic-development

⭐ 1,141 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/data-goblin/power-bi-agentic-development) · [官网](https://data-goblins.com) · 个人维护

**为 Claude Code/Copilot 提供 Power BI 技能的插件市场**

一个 Anthropic 格式的插件市场仓库，收录面向 Power BI 与 Microsoft Fabric 的技能、子代理与钩子，覆盖语义模型、DAX、TMDL、PBIP 项目、报表与自定义视觉等主题。通过 `claude plugin marketplace add` 注册后按需安装子插件，兼容 Copilot CLI（读取同一 marketplace.json 清单，代理文件用双扩展名适配两工具）。钩子为确定性校验（PBIR/TMDL/RDL/编译检查），可经 config.yaml 逐项关闭。每周发布，26.26–26.38 为声明的不兼容过渡区间。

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

- 技能/子代理/钩子三类插件，含 tabular-editor、pbi-desktop、pbip 等插件
- 同一 marketplace.json 同时支持 Claude Code 与 Copilot CLI 安装
- 确定性钩子校验：C# 脚本编译、PBIR/TMDL/RDL 验证，可逐项配置开关
- 每周发布，版本过渡区间 26.26–26.38 明确声明破坏性变更

## 适用场景

- 让编码代理学习 Power BI 语义模型与 TMDL 领域知识
- 在代理编辑 TMDL/C# 脚本后自动做校验检查
- 用 Copilot CLI 装载同一套 Power BI 技能

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26: - A *marketplace* hosts *plugins* that you can install. Plugins are a collection of resources that help coding agen
> L27: - This marketplace is focused on everything to help your agent work well with Power BI and Fabric: Power BI skills,
> L129: - **Skills** teach agents domain knowledge and workflows. They activate automatically based on task context, or ca

## 星数曲线

```mermaid
xychart-beta
    title "data-goblin/power-bi-agentic-development 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1104 --> 1144
    line [1107, 1110, 1113, 1114, 1116, 1117, 1118, 1120, 1122, 1123, 1125, 1126, 1128, 1129, 1130, 1131, 1133, 1135, 1136, 1137, 1138, 1141]
```

2026-11-24 1,107 → 2026-12-23 1,141（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `479a59e30b9f` · [字段定义](../../DATASET.md)*
