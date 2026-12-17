# Feloguarin/ai-fluency

⭐ 87 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Feloguarin/ai-fluency) · [官网](https://feloguarin.github.io/ai-fluency/) · 个人维护

**本地分析 AI 编码工具会话日志，生成个人 AI 使用习惯报告**

单文件 Python 工具，读取本机上 Claude Code、Codex、Cursor 等工具已保存的会话日志，将使用记录切分为任务并统计 8 项习惯占比，输出 1-5 级别、习惯明细与下一步改进文本的 HTML 报告。全部处理在本机完成，报告不做网络调用；可选的 Compare 功能需用户同意并经 Google/GitHub 登录后仅上传取整的级别与分数。依赖 Python 3.8+，引擎仅用标准库。习惯框架来自 Anthropic 的 4D AI Fluency 框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取本机 AI 工具日志生成 1-5 级别与 8 习惯报告，不上传数据
- 支持 Claude Code、Cowork、Codex、Cursor、Google Antigravity、Vercel fx 六种工具日志
- 单文件引擎，仅用 Python 标准库
- 可选 Compare 功能仅上传按 10% 取整的分数，可随时删除

## 适用场景

- 了解自己在 AI 辅助编码中的习惯分布与所处级别
- 获取可直接粘贴给 AI 的改进设置文本
- 保留超过 30 天的 Claude Code 会话历史用于长期追踪

## 场景标签

 · 领域:开发者工具/使用分析

## 证据(README 行号)

> L105:     L["Your AI logs<br/>Claude Code, Codex, Cursor,<br/>Cowork, Antigravity, fx"] --> E["AI Fluency engine<br/>(on
> L111: 1. **Read.** The engine reads your AI tools' logs. It never changes them.
> L116: ## Works with

## 星数曲线

```mermaid
xychart-beta
    title "Feloguarin/ai-fluency 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-12 85 → 2026-12-17 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bbb6a62fbed0` · [字段定义](../../DATASET.md)*
