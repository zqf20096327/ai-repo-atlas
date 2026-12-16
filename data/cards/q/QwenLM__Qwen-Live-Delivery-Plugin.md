# QwenLM/Qwen-Live-Delivery-Plugin

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/QwenLM/Qwen-Live-Delivery-Plugin) · 组织维护 · 中文 README

**面向 Codex 等 agent 的边交付边纠偏任务插件**

面向长时任务的轻量插件，让 agent 在执行过程中持续交付可用版本，用户可随时追加需求并调整方向（human-in-the-loop）。由三个模块组成：引导 agent 做最小可用版本的 Live Delivery Skill（$ld:go）、用 ld_begin/ld_publish/ld_status/ld_done 管理交付计划与版本快照的 MCP、以及在续轮或工具调用后把用户反馈注入上下文并阻止过早结束的 Lifecycle Hooks。附带本地浏览器工作台，用于查看进度、预览下载版本、发送需求与调整预算。首发支持 Codex CLI（Linux/macOS，Node.js 22+），Qwen Code 与 Claude Code 仅支持 CLI 启动任务；不附带模型或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模块机制：Skill 引导 + MCP 交付状态管理 + Hooks 反馈注入
- 保留完整版本快照与预览条目，预算耗尽或停止后已交付版本仍可用
- 本地浏览器工作台：预览/下载版本、发送需求、调整时间预算（最长 7 天）
- 同一 Codex 线程可中断续传以接收新消息

## 适用场景

- 让 agent 长时间跑任务时随时插手改方向
- 逐步迭代网站/工具类项目，每个版本都能试用后再提需求
- 给 agent 设时间预算，到点自动收尾

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: As long-horizon AI agents become increasingly mainstream, a very real concern remains: have you ever felt uneasy ha
> L13: 1. **Live Delivery Skill** (`$ld:go`): Guides the Agent to choose a minimal usable first version, plan each next ve
> L75: Run `claude plugin marketplace add QwenLM/Qwen-Live-Delivery-Plugin` and `claude plugin install ld@qwen-live-delive

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-Live-Delivery-Plugin 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30 --> 61
    line [32, 42, 45, 46, 48, 49, 50, 51, 52, 53, 54, 56, 58, 59, 59]
```

2026-11-17 32 → 2026-12-16 59（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `422f49ea071c` · [字段定义](../../DATASET.md)*
