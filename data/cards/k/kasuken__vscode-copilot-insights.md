# kasuken/vscode-copilot-insights

⭐ 38 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/kasuken/vscode-copilot-insights) · [官网](https://marketplace.visualstudio.com/items?itemName=emanuelebartolesi.vscode-copilot-insights) · 个人维护

**VS Code 扩展：在编辑器内查看 GitHub Copilot 配额与用量**

面向 GitHub Copilot 个人用户的 VS Code 扩展，本地读取账户的套餐、配额、重置窗口与 AI credit 数据，提供侧边栏视图、状态栏指示器、计费周期对比、按项目/分支的用量归属估算、burn-down 图表与用量预测。数据仅本地存储（默认保留 7 天、上限 5,000 条区间），支持可选的突增提醒、个人预算与工作日历配速；提供 Markdown/JSON 导出与 Copilot Chat 的 #copilotQuota 工具集成。注意项目/分支归属仅在窗口保持焦点时为估算值。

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

- 侧边栏展示套餐、配额、重置时间与组织访问信息
- 每日汇总的本地用量历史与 burn-down 图表
- 可配置状态栏指示器（7 种样式）与后台轮询
- 内置离线模型费率表与 token 成本估算器

## 适用场景

- 查看本月 AI credit 剩余额度与消耗趋势
- 监控计费周期内配额消耗速度并设置提醒
- 将当前用量导出为 Markdown/JSON 分享或归档
- 在 Copilot Chat 中询问剩余额度

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5:  See your GitHub Copilot plan, quotas, reset window, and AI credit usage trends directly inside VS Code.
> L9: Copilot Insights gives you a fast, local view of the quota and entitlement data already associated with your GitHub 
> L173: Ask Copilot Chat about your quota — reference the `#copilotQuota` tool in your prompt (or just ask "how many AI cr

## 星数曲线

```mermaid
xychart-beta
    title "kasuken/vscode-copilot-insights 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [38, 37, 38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `7ee94b2e2411` · [字段定义](../../DATASET.md)*
