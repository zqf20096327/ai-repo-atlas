# iam26phi/ai-wrapped

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/iam26phi/ai-wrapped) · [官网](https://iam26phi.github.io/ai-wrapped/demo/) · 个人维护 · 中文 README

**把本地 coding agent 会话日志生成年度回顾 HTML 页**

读取本机各 coding agent（Claude Code、Codex、Hermes、OpenClaw、Cursor 等）已保存的会话日志，统计消息数、时间分布、最常使用的 agent、agent 自主开启的会话数、口头禅等，生成单个自包含动画 HTML 页面。全程本地只读运行，无网络调用与依赖，支持 SSH 采集多台机器并去重；提供三种主题与 zh-TW 语言，可通过 story.json 自定义文案。Claude Code 默认 30 天清理日志，其统计通常只覆盖近数周或数月。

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

- 读取 7 种本地 coding agent 的会话日志并生成单文件 HTML 年度回顾
- 本地只读运行，无网络调用、无遥测、无第三方依赖
- 支持经 SSH 采集多台机器的日志并按会话去重
- 三种主题与 en/zh-TW 语言，story.json 可覆盖标题与文案

## 适用场景

- 回顾一年里与 coding agent 的使用量和使用习惯
- 在多台机器间汇总 agent 会话统计
- 以自定义主题生成可分享的年度报告页面

## 场景标签

 · 领域:开发工具/日志统计可视化

## 证据(README 行号)

> L5: `ai-wrapped` reads the conversation logs your coding agents already keep on your machines and turns them into one an
> L91: - Everything runs on your machines. There are no network calls, no telemetry, no dependencies.
> L125: scripts/collect.py   read-only scanner, prints one JSON (runs locally or over ssh)

## 星数曲线

```mermaid
xychart-beta
    title "iam26phi/ai-wrapped 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `eb2a590af763` · [字段定义](../../DATASET.md)*
