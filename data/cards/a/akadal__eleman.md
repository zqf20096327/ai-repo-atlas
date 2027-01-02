# akadal/eleman

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/akadal/eleman) · [官网](https://eleman.akadal.tr) · 个人维护

**为 AI 助手提供的个人记忆库：纯 markdown+git，无需运行服务**

一个 GitHub 模板仓库，用户克隆后由 AI 助手读写作为长期记忆。结构为两层：append-only 的 inbox 原始日志，经 consolidation 整理成带预算的领域主题文件；单一写入门保证对话期间只写 inbox。带 lint 校验、事实唯一归属、时间语法（[日期→] 等）与 "I don't know" 弃答机制。仅依赖 Python 3.9+ 标准库、git 与 POSIX shell，无守护进程、数据库或 API key。隐私上要求私有仓库、secret/ 目录结构性排除、默认拒绝数据外传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 markdown + git 存储，无 daemon/数据库/API key，仅用 Python 标准库
- 两层记忆：append-only 原始日志 + 可重建的蒸馏领域文件，单一写入门
- 时间语法区分发生/持续/曾真/从未真四种事实状态，lint 为唯一提交门槛
- 弃答（abstention）为一等结果并有度量，secret/ 结构性排除于整合流程

## 适用场景

- 让 Claude Code/Codex/Cursor 等代理跨会话记住我的个人信息
- 避免把生活内容反复粘贴进 prompt 或交给托管记忆服务
- 以纯文本和 git log 审计助手掌握的全部记忆内容

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L19: eleman is the third option: **a repository your assistant reads and writes as its long-term memory.**
> L21: database, no API key. Any agent that can read files can use it — Claude Code, Codex, Cursor, or the
> L118: Python 3.9 or newer with the standard library, git and a POSIX shell (on Windows, the one that comes with

## 星数曲线

```mermaid
xychart-beta
    title "akadal/eleman 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-04 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c69258675f9` · [字段定义](../../DATASET.md)*
