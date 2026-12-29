# Nightbr/factorai

⭐ 37 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Nightbr/factorai) · [官网](https://factorai.build/) · 个人维护

**同时管理多个 AI 编码 agent 会话的桌面开发环境**

factorai 是一款面向 AI 时代的桌面应用（alpha），以会话而非文件为工作单元：并行运行多个真实的 claude/codex CLI 会话，后台以 cron 定时执行已保存的提示词任务，跨会话全文检索对话记录，并排展示变更、diff 与提交图。无遥测、无账户，凭据存系统钥匙串，支持语音听写。提供 macOS/Linux/Windows 安装包，需已登录 Claude Code 或 Codex，源码构建见 CONTRIBUTING。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行运行多个真实 claude/codex CLI 会话，含状态指示与桌面通知
- Routines：按项目保存提示词并用 cron 定时后台执行
- 全量对话记录的全文检索，直接读取 ~/.claude 与 ~/.codex，不复制数据
- 本地隐私设计：无遥测、无账户，凭据存系统钥匙串

## 适用场景

- 同时管理多个 AI 编码 agent 的后台任务并在其等待决策时收到通知
- 定时跑夜间任务分诊、每周依赖升级等例行工作
- 按项目分组浏览、搜索历史 agent 会话记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: factorai is built the other way round: **the unit of work is a session, not a
> L30: Each session is the real `claude` or `codex` CLI in a real terminal, and keeps
> L68: No telemetry, no factorai account, no cloud service. factorai drives the CLIs

## 星数曲线

```mermaid
xychart-beta
    title "Nightbr/factorai 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-22", "2026-12-27", "2026-12-29"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-30 34 → 2026-12-29 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d6add50645c5` · [字段定义](../../DATASET.md)*
