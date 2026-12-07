# AskTheWay/dsh-auto-memory

⭐ 146 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AskTheWay/dsh-auto-memory) · 个人维护 · 中文 README

**给 DeepSeek Harness 代理加可审计持久记忆的插件**

以 dsh 插件形式提供的持久记忆子系统：代理写入的记忆以 Markdown 文件存储于 $DSH_HOME/memory/，每条记忆带四态信任机（candidate/verified/disputed/superseded）与逐字证据引用，仅用户可在面板授予 verified；注入按字节预算经系统提示词索引交付，带召回漏斗、健康看板、有效期（validUntil）与运行时设置。与 Claude Code 记忆格式互通（导入/导出、AGENTS.md 桥）。需 Node ^22.19||>=24 与 @deepseek-ai/dsh >= 0.1.5-rc.2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四态信任机：candidate 出生、仅用户可授 verified、争议记忆不再注入
- 每次注入留审计日志，含召回漏斗与健康看板
- 零服务器、零嵌入，记忆为普通 Markdown 文件（可手改、grep、git 管理）
- 支持 Claude Code 记忆导入/导出与 AGENTS.md 桥接

## 适用场景

- 让 dsh 编码代理跨会话记住用户偏好与项目上下文
- 需要审计每条记忆来源与注入记录的团队
- 把 Claude Code 里的既有记忆迁移到 dsh 并可回退

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L24: dsh-auto-memory — persistent memory for DeepSeek Harness
> L73: `dsh-auto-memory` closes that gap natively:
> L232: Requires `@deepseek-ai/dsh >= 0.1.5-rc.2` (Node `^22.19 || >=24`). Works with

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-auto-memory 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 101 --> 150
    line [105, 124, 128, 129, 132, 133, 135, 136, 137, 138, 137, 139, 140, 142, 144, 145, 146]
```

2026-11-07 105 → 2026-12-07 146（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ccf2d9f6a03f` · [字段定义](../../DATASET.md)*
