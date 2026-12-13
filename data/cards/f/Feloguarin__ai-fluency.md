# Feloguarin/ai-fluency

⭐ 85 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Feloguarin/ai-fluency) · [官网](https://feloguarin.github.io/ai-fluency/) · 个人维护

**分析本地 AI 编程工具日志，生成使用习惯评估报告**

单个 Python 文件构成的本地分析引擎：读取 Claude Code、Codex、Cursor、Antigravity、Vercel fx 等 AI 编程工具留在本机的会话日志，把工作拆分为任务并统计 8 种习惯的占比，输出 1-5 级水平评估与改进建议的 HTML 报告。全部计算在本机或浏览器标签页内完成，不上传数据、不发网络请求。习惯体系源自 Anthropic 的 4D AI Fluency 框架。不足 20 个样本的习惯不计入评级。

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

- 读取本机已有 AI 工具日志，生成 1-5 级水平与 8 项习惯报告
- 单文件 Python 实现，仅用标准库，支持 CLI/浏览器两种运行方式
- 统计基于完整任务而非单条消息，只计真实验证动作（跑测试/构建）
- Compare 功能需用户明确同意并经 GitHub 登录，可选参与

## 适用场景

- 评估自己使用 AI 编程工具的工作习惯与水平
- 获得可直接粘贴给 AI 的配置改进建议
- 本地留存超过 30 天的 Claude Code 会话历史备份

## 场景标签

 · 领域:开发者工具/AI 编程工作流分析

## 证据(README 行号)

> L5: It reads the session history your AI tools already keep on your computer and shows you your
> L116: 1. **Read.** The engine reads your AI tools' logs. It never changes them.
> L121: ## Works with

## 星数曲线

```mermaid
xychart-beta
    title "Feloguarin/ai-fluency 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-12 85 → 2026-12-13 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `a0bba9a16109` · [字段定义](../../DATASET.md)*
