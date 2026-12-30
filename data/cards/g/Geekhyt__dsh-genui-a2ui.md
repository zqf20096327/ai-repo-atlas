# Geekhyt/dsh-genui-a2ui

⭐ 17 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Geekhyt/dsh-genui-a2ui) · [官网](https://www.npmjs.com/package/dsh-genui-a2ui) · 个人维护 · 中文 README

**DeepSeek Harness 的 A2UI 生成式界面插件：对话内渲染交互组件与图表**

基于 Google A2UI 1.0 标准实现的 DeepSeek Harness 插件：AI 在对话中输出结构化 JSON，由宿主原生渲染 64 种交互组件、26 类 ECharts 图表、Mermaid 流程图，支持流式边生成边上屏、本地 0ms 交叉筛选与高危操作审批确认卡。64 个组件拆分为四个按域加载的 Skill 以降低 Prompt Token 消耗；可通过插件页面一键安装、dsh 命令行安装或源码构建，依赖 DSH >= 0.2.0，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话内流式渲染 64 种组件、26 类图表与 Mermaid 图
- 图表与表格本地 0ms 双向交叉筛选，支持 PNG/CSV 导出
- 高危操作弹出审批确认卡，确认后任务才继续
- 组件按 a2ui/a2ui-analytics/a2ui-devops/a2ui-forms 四个域按需加载

## 适用场景

- 让 AI 助手在对话中生成可交互的业务看板与测算器
- 执行高危配置变更前先在界面中核对差异并确认
- 在对话中查看微服务拓扑、调用链瀑布与日志定位

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: `dsh-genui-a2ui` 将 Google 开源的 A2UI（Agent to User Interface）标准带入 DeepSeek Harness。简单问题依然用文字快回；遇到数据对比、测算推演、代码审阅或复杂流程时，
> L181: - **官方接口实现，原生 + PTC 双模式按需加载**：基于官方插件接口构建，无任何宿主魔改，原生支持 DeepSeek Harness 标准工具调用与 PTC（`run_code`）双模式；首屏核心包约 22.7 KB（g

## 星数曲线

```mermaid
xychart-beta
    title "Geekhyt/dsh-genui-a2ui 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3 --> 18
    line [4, 5, 7, 8, 9, 10, 12, 13, 15, 16, 17, 17]
```

2026-12-01 4 → 2026-12-30 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `159b02352aad` · [字段定义](../../DATASET.md)*
