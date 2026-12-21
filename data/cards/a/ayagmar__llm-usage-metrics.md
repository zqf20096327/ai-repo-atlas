# ayagmar/llm-usage-metrics

⭐ 39 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ayagmar/llm-usage-metrics) · [官网](https://ayagmar.github.io/llm-usage-metrics/) · 个人维护

**聚合 17 个 AI 编码工具本地会话日志，生成 token 与成本报告**

一个 npm CLI，读取本机及通过 ssh 访问的其他机器上 17 种 AI 编码工具（Claude Code、Codex、Gemini CLI、OpenCode、pi 等）的本地会话日志，归一化为统一 UsageEvent 后输出按天/小时/项目/会话的 token 与估算成本报告；内置定价快照，无网络也可首跑；SQLite 事件账本保留已删除文件的历史；提供交互式 HTML 报告、JSON/Markdown 导出，另附 @ayagmar/agent-sessions 解析库与面向编码 agent 的技能包。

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

- 读取 17 种 AI 编码工具的本地会话日志并归一化为统一事件形状
- 按天/周/月/小时/项目/会话的 token 与估算成本报告，支持 5 小时计划窗口与订阅价格对比
- SQLite 本地事件账本保留已离开磁盘文件的历史，可 prune 清理
- 多机聚合（ssh）、交互式自包含 HTML 报告与 JSON Schema 版本化输出

## 适用场景

- 统计我在各家编码 agent 上的 token 消耗与花费
- 对比订阅价格与按 API 计价的用量差距
- 跨多台机器汇总 AI 编码工具使用历史
- 把用量数据与本地 Git 活动关联分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L18: `llm-usage-metrics` reads local session data from 17 AI coding tools, on this machine and on others you reach over 
> L82: ## Supported sources
> L176: The repository ships an agent skill that teaches Claude Code, Codex, Pi, and other agents which `llm-usage` comman

## 星数曲线

```mermaid
xychart-beta
    title "ayagmar/llm-usage-metrics 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-21"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-22 36 → 2026-12-21 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `96b2e0baf097` · [字段定义](../../DATASET.md)*
