# wm94i/Work-Review

⭐ 1,854 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/wm94i/Work-Review) · [官网](https://aiqst.com) · 个人维护 · 中文 README

**本地优先的个人工作记录工具，生成日报并可就记录提问**

桌面端个人工作回顾工具：自动记录前台应用、浏览器页面、窗口标题、使用时长及可选截图与 OCR 文本，汇总为统一时间线与统计视图，支持项目时间归属、会话聚合与敏感信息匿名化过滤。在本地记录之上提供两种问答/摘要模式：零配置的基础模板，以及用户自行配置模型后的 AI 增强模式；日报支持 Markdown/Obsidian 分节导出。数据默认存于本地 SQLite，明确声明不面向员工监控场景。macOS/Windows/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动记录前台应用、浏览器页面、窗口标题与时长，可选截图与 OCR
- 基础模板模式零配置生成结构化日报，AI 增强模式调用自配置模型
- 本地 SQLite 存储，支持逐应用匿名化/忽略、敏感词过滤与域名黑名单
- 助手扩展：本地 SKILL.md 技能、定时只读任务、MCP 工具逐次审批

## 适用场景

- 回顾今天和最近几天实际做了什么、时间花在哪
- 快速拼装当天/本周/本月的工作日报并导出到 Obsidian
- 按项目规则统计任务耗时与上下文切换情况

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A local-first personal work review tool that records context, helps you review your day, and generates daily report
> L174: The core of Work Review is always **local recording**. AI's role is to make records easier to read and review, not
> L181: Supported providers: Ollama (local) / LM Studio (local) / OpenAI compatible / DeepSeek / Qwen / Zhipu / Kimi / Dou

## 星数曲线

```mermaid
xychart-beta
    title "wm94i/Work-Review 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1807 --> 1858
    line [1817, 1811, 1825, 1827, 1828, 1831, 1829, 1830, 1831, 1834, 1833, 1837, 1839, 1838, 1840, 1842, 1849, 1854]
```

2026-11-01 1,817 → 2026-12-04 1,854（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `6e039f6a3a29` · [字段定义](../../DATASET.md)*
