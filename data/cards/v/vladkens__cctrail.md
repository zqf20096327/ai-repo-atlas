# vladkens/cctrail

⭐ 13 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vladkens/cctrail) · [官网](https://crates.io/crates/cctrail) · 个人维护

**读取本地 AI 编码会话历史，按项目统计时间、token 与成本**

一个 Rust 编写的 CLI 工具，带 ratatui 交互式 TUI：读取 Claude Code、Codex、pi、fx 的本地会话历史，按项目汇总活跃时长（空闲间隙不计）、token 用量与按当日 API 价格折算的估计成本，并支持按天/周/月、按模型或分组输出文本与 JSON 报告。零配置即可运行，worktree 与 clone 归并到同一仓库；提供 export/import 在机器间迁移统计，数据全程留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 活跃时长统计：五分钟窗口合并、并行项目分摊、去重计数
- 按当日 API 价格（models.dev）逐请求估算成本
- 交互式 TUI：项目/模型/时间线视图与鼠标操作，支持 JSON 脚本化报告
- export/import 以 SQLite 文件迁移或备份会话统计，不保存提示词文本

## 适用场景

- 查看各项目在 AI 编码助手上花费的真实时间与 token
- 把订阅用量与按 API 价格折算的成本做对比
- 在多台机器间迁移或备份使用统计

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: `cctrail` reads the local history of Claude Code, Codex, pi and
> L27: - 📊 **Scriptable.** Reports by day, week or month, per project, group or model, and JSON.

## 星数曲线

```mermaid
xychart-beta
    title "vladkens/cctrail 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1438a43e815b` · [字段定义](../../DATASET.md)*
