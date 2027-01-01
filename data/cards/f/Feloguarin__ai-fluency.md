# Feloguarin/ai-fluency

⭐ 88 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Feloguarin/ai-fluency) · [官网](https://feloguarin.github.io/ai-fluency/) · 个人维护

**本地分析 AI 编码工具使用记录，生成习惯报告**

单文件 Python 工具（仅标准库），读取本机 AI 编码工具已有的会话日志，把工作拆分为任务并统计 8 项习惯占比，输出 1-5 级水平评估与改进建议的 HTML 报告，全程本地运行、不上传数据；可选的 Compare 功能经用户同意后仅上传取整后的等级与习惯分数。等级为 beta，阈值自述未经专业度验证，习惯需 20 个可用样本与 80% 覆盖率才计入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取本地 AI 工具日志，单 Python 文件、仅用标准库
- 统计 8 项习惯并给出 1-5 级评估与下一步练习建议
- 全部本地运行，报告无网络调用，日志只读不改
- 支持的 6 种工具包括 Claude Code、Codex、Cursor、Antigravity、fx

## 适用场景

- 了解自己使用 AI 编码工具的 8 项习惯占比
- 获得一份等级评估和可粘贴到 AI 的改进规则
- 本地保留超过 30 天的 Claude Code 会话存档

## 场景标签

 · 领域:开发者工具/使用分析

## 证据(README 行号)

> L5: It reads the session history your AI tools already keep on your computer and shows you your
> L118:     L["Your AI logs<br/>Claude Code, Codex, Cursor,<br/>Cowork, Antigravity, fx"] --> E["AI Fluency engine<br/>(on
> L126: 3. **Count.** It splits your work into tasks and counts each habit as "x of n tasks".

## 星数曲线

```mermaid
xychart-beta
    title "Feloguarin/ai-fluency 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 84 --> 89
    line [85, 87, 88, 88]
```

2026-12-12 85 → 2027-01-01 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3028442f000b` · [字段定义](../../DATASET.md)*
