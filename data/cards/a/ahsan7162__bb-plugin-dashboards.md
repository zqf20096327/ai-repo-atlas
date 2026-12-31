# ahsan7162/bb-plugin-dashboards

⭐ 11 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ahsan7162/bb-plugin-dashboards) · [官网](https://muhammad-ahsan-dev.vercel.app/products/bb-dashboards) · 个人维护

**bb 插件：让 agent 按提示生成可保留、可交互的面板**

bb 的一个插件，用户在任意线程中用提示词请求面板、报告或追踪器；agent 通过插件的 dashboards 技能生成 OpenUI Lang 程序并调用 dashboard_save 保存，插件先校验程序、通过后存为新版本，并在回复中生成可在侧边栏打开面板的卡片。面板支持筛选、标签页、搜索、下钻等交互且不调用模型；可从文件、git 状态、PR、MCP 只读工具或经批准的脚本加载数据并自动刷新。版本保留最近 100 个，可查看与恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词生成面板，改动通过再次提问或 Edit 模式指定部件完成
- 筛选/标签页/搜索等交互不调用模型，响应即时
- 数据源含文件、git/PR、MCP 只读工具、已批准脚本，可自动刷新（最短 10 秒）
- 100 个组件：OpenUI 面板库 45 个 + 插件自有 55 个

## 适用场景

- 在 bb 线程里生成并保留订单、指标等业务面板
- 让 agent 基于 git 分支与 PR 状态生成开发看板
- 通过 MCP 连接只读工具，让面板自行刷新数据

## 场景标签

 · 领域:开发工具/数据可视化

## 证据(README 行号)

> L5: A bb plugin for dashboards you build by asking an agent and keep. The agent writes the dashboard as an OpenUI Lang p
> L11: - Turns a prompt such as "build me a dashboard of this week's orders by channel" into a saved dashboard that opens 
> L21: 2. **Save.** The agent loads the plugin's `dashboards` skill, gathers the data with the tools it has, and calls `da

## 星数曲线

```mermaid
xychart-beta
    title "ahsan7162/bb-plugin-dashboards 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 12
    line [5, 6, 7, 8, 9, 10, 11, 11]
```

2026-12-09 5 → 2026-12-31 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0e69e918e14d` · [字段定义](../../DATASET.md)*
