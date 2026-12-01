# mindsdb/anton

⭐ 753 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/mindsdb/anton) · [官网](https://mindsdb.github.io/anton/) · 组织维护

**自改进通用 agent 运行时：接任意任务，自主规划执行**

Anton 是驱动 MindsHub Cowork 的开源 agentic harness，也可在终端独立运行。用户描述目标结果，agent 自行规划步骤并执行：发邮件、管理日历、定时报告、抓取网页、现场写代码做分析等。核心机制包括执行 scratchpad（单一核心动态承担 web/DB/文件等任务）、凭据保险库（阻止密钥暴露给 LLM）、多层记忆与持续学习（rules/lessons/topics 文件）、web_search/web_fetch 工具按 LLM provider 路由。提供 CLI 安装脚本与 Cowork Web/桌面入口，MIT 许可，匿名统计可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行 scratchpad 单一核心 harness 动态承担 web/DB/文件等任务
- 凭据保险库防止 secrets 暴露给 LLM，配合隔离代码执行
- 多层记忆与持续学习：episodes/rules/lessons/topics 工作区结构
- web_search/web_fetch 按 provider 路由，兼容端点可配 Exa 或 Brave

## 适用场景

- 描述目标让它代发邮件、清理收件箱、管理日历
- 从多个数据库拉数并生成定时报告或仪表盘
- 让它自己编写并部署 WhatsApp/Telegram 集成
- 工作流自动化：监控数据源变化并自动响应

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Anton is the open-source agentic harness that powers **MindsHub Cowork** — a self-improving AI agent you can hand a
> L69: What happens next is the interesting part. At first, Anton doesn't have any particular skill related to this questi

## 星数曲线

```mermaid
xychart-beta
    title "mindsdb/anton 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 752 --> 760
    line [758, 759, 757, 756, 755, 753, 753]
```

2026-10-29 758 → 2026-12-01 753（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `bbfc5ed36daa` · [字段定义](../../DATASET.md)*
