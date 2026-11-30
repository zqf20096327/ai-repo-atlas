# wm94i/Work-Review

⭐ 1,840 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/wm94i/Work-Review) · [官网](https://aiqst.com) · 个人维护 · 中文 README

**本地优先的个人工作回溯工具，自动记录并生成日报**

桌面应用，自动记录前台应用、浏览器页面、窗口标题、使用时长与可选截图/OCR，汇总为时间线供回溯、统计与提问；核心是本地记录，数据默认存 SQLite。AI 为可选增强：未配置模型时用零配置的基础模板输出结构化日报，配置后走自选模型做问答与摘要；支持 Markdown/Obsidian 导出、敏感关键词过滤、每应用匿名化等隐私控制。提供 macOS/Windows/Linux 安装包，明确不面向员工监控场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自动记录前台应用、窗口标题、浏览器 URL、时长与可选截图/OCR
- 本地 SQLite 存储，AI 默认关闭，模型调用走用户自己的 API key
- 日报支持 Markdown/Obsidian 导出、段落管理与自动导出
- Assistant 扩展：本地 SKILL.md 工作流、定时任务、MCP 工具逐次审批

## 适用场景

- 回顾自己一天/一周实际做了什么、时间花在哪
- 快速生成并整理每日/每周工作报告
- 对本地记录提问，如某任务花了多久

## 场景标签

 · 领域:个人效率/时间追踪

## 证据(README 行号)

> L5:  A local-first personal work review tool that records context, helps you review your day, and generates daily report
> L164: The core of Work Review is always **local recording**. AI's role is to make records easier to read and review, not
> L171: Supported providers: Ollama (local) / LM Studio (local) / OpenAI compatible / DeepSeek / Qwen / Zhipu / Kimi / Dou

## 星数曲线

```mermaid
xychart-beta
    title "wm94i/Work-Review 星数(近 18 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1809 --> 1842
    line [1816, 1818, 1819, 1817, 1811, 1825, 1827, 1828, 1831, 1829, 1830, 1831, 1834, 1833, 1837, 1839, 1838, 1840]
```

2026-10-28 1,816 → 2026-11-30 1,840（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fe4fd8b272f9` · [字段定义](../../DATASET.md)*
