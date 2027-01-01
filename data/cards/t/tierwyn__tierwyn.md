# tierwyn/tierwyn

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tierwyn/tierwyn) · [官网](https://tierwyn.dev) · 个人维护

**自托管的 coding agent 编排面板：一个网页驱动多个 agent CLI**

Tierwyn 是一个面向个人的自托管 Web UI，驱动用户已安装并登录的编码 agent CLI（Claude Code、Codex、Cursor 等 15 个），模型调用均经由对应 CLI 发生。它将各 agent 输出归一化为单一事件流，会话存于 SQLite；支持 agent 间委派生成子任务、定时任务、语音输入输出、服务端插件、检查点恢复、UI 内 Git 操作、远程主机节点与手机 PWA。默认以用户权限运行 agent，可选 bubblewrap 沙箱。定位为单人自用，非多租户 SaaS 或托管沙箱。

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

- 15 个 CLI agent 通过同一选择器调用，输出归一化为单一事件流
- agent 可委派生成其他 agent，结果回传父会话
- 定时/cron 任务、多步计划与流水线
- 检查点恢复、远程主机节点、可安装 PWA 与推送通知

## 适用场景

- 在一处面板同时操作已安装的多个编码 agent CLI
- 定时执行多步骤 agent 任务流水线
- 通过手机 PWA 远程查看和下发 agent 任务
- 在自家局域网机器上自托管运行，agent 使用本机真实权限

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Tierwyn, said "TEER-win", is **a meta-harness for coding agents**. One browser UI for the agents you already run, at
> L9: Tierwyn drives the agent CLIs you have installed and signed in to, so every model call goes through that CLI. It str
> L20: **Fifteen CLI agents behind one picker:** Claude Code, Codex, Cursor, Grok Build, Qwen Code, Kimi Code, OpenCode, H

## 星数曲线

```mermaid
xychart-beta
    title "tierwyn/tierwyn 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f3d140b25fa2` · [字段定义](../../DATASET.md)*
