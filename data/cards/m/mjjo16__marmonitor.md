# mjjo16/marmonitor

⭐ 27 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mjjo16/marmonitor) · 个人维护

**tmux 状态栏实时监控 Claude/Codex/Gemini AI 编码会话**

以 npm 包 + tmux 插件形式提供的多会话监控工具：后台守护进程每 2 秒扫描本机的 AI agent 进程与会话文件，在 tmux 状态栏显示各 agent 会话数、阶段徽章（等待批准/思考中/执行工具）与编号提醒；支持按键直接跳转到对应 tmux pane、复制最近一轮 AI 回复到其他会话、查看完整状态与活动日志（工具调用、token 用量，7 天保留）。零插桩设计：无需 API key，不改 agent 代码，从进程与会话文件外部读取。核心机制是进程-会话文件绑定管线（身份解析→文件绑定→纠正→缓存/历史），处理 /clear、同目录多会话等情况。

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

- tmux 状态栏显示会话数、阶段提醒与 Option+1~5 快速跳转
- 零插桩：无 API key、无插件，外部读取进程与会话文件
- 进程-会话绑定管线处理 /clear、陈旧 PID、同目录并行会话
- activity 日志记录文件编辑、bash 命令与 token 用量（7 天保留）

## 适用场景

- 同时开多个 Claude Code/Codex/Gemini 会话时及时发现等待批准的会话
- 统计每天跨项目 AI 会话的 token 消耗
- 把一个会话的 AI 回复复制到另一个会话继续工作

## 场景标签

 · 领域:开发者工具/AI 会话监控

## 证据(README 行号)

> L3:  tmux status bar monitor for Claude Code, Codex & Gemini — track AI coding sessions in real time
> L48: **Zero instrumentation** — no API keys, no agent plugins, no code changes. marmonitor reads local process info and 
> L56: None of the major AI coding agents expose an external API for session introspection. There's no `claude sessions li

## 星数曲线

```mermaid
xychart-beta
    title "mjjo16/marmonitor 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d3553020ba0` · [字段定义](../../DATASET.md)*
