# cheapbutsimilar/Agent-Meter

⭐ 12 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cheapbutsimilar/Agent-Meter) · 个人维护 · 中文 README

**任务栏/菜单栏小组件，监控各家 AI 编码 CLI 的用量与额度**

基于 Rust + Tauri 2 的桌面小组件（Windows 任务栏 / macOS 菜单栏 / 桌面浮动卡），面向同时使用多个 AI 编码 CLI 的用户。读取本机各 CLI 的会话日志与各服务的官方额度端点，显示 5 小时/周/日限额百分比、按当前速度的耗尽预测、按公开 API 价格折算的等价成本，并提供 14/30 天的 token 与成本图表、按项目/模型的用量分析和 CSV 导出。全部数据本地处理，无服务器与遥测；部分用量端点为未公开的内部接口。提供 Windows 安装包与 macOS dmg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地日志与官方端点，显示 9 个 CLI 的限额百分比与重置时间
- 按近期速度预测额度耗尽时间并在紧急时提醒
- 按公开 API 价格估算日/7 天/30 天等价成本，支持 USD/KRW
- 100% 本地运行、零遥测，发布由公开 GitHub Actions 工作流构建

## 适用场景

- 同时使用 Claude Code、Codex、Gemini CLI 时查看哪个额度先耗尽
- 监控订阅额度并估算等价 API 开销
- 导出 CSV 分析各项目、各模型的 token 与成本分布

## 场景标签

 · 领域:开发工具/AI 编码工具监控

## 证据(README 行号)

> L5: Live usage limits for **Claude Code · Codex · Gemini CLI · Antigravity · Grok · MiniMax · Z.AI · Qwen · DeepSeek**,
> L30: make it to the reset**. AgentMeter reads the official limit percentages from each service and the usage logs on
> L149: ## How it works

## 星数曲线

```mermaid
xychart-beta
    title "cheapbutsimilar/Agent-Meter 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 15
    line [10, 11, 13, 14, 13, 12, 12]
```

2026-12-03 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `542cd235b30e` · [字段定义](../../DATASET.md)*
