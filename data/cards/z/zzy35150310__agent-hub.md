# zzy35150310/agent-hub

⭐ 4 · Python · 推送 2026-12-13 · [GitHub](https://github.com/zzy35150310/agent-hub) · 个人维护 · 中文 README

**把多个 AI coding agent CLI 拉进同一群聊协同干活**

一个本地 Python 服务，将已安装的 AI coding CLI（Codex、Claude Code、OpenCode、Qwen 等 18 个内置成员）接入统一界面：群聊模式按 @ 指定应答者，主持模式由主持人 agent 生成 JSON 任务计划、按依赖排队派发并汇总结果。成员间通过同一工作目录里的真实文件交接产出，而非互传 API 字符串。要求 Python 3.8+、零依赖，各成员 CLI 需已安装并登录；仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 18 个 coding agent 成员，扫描 PATH 自动检测可接入的 CLI
- 主持模式生成 JSON 任务计划，自动拆解、按依赖排队并汇总答复
- 成员间靠文件交接产出（fx.py / cli.py 等真实文件）
- 8 组容错断言测试通过，产物留存于 ~/.agent-hub/runs/

## 适用场景

- 在同一个窗口里比较多个 AI coding agent 对同一问题的回答
- 让一个 agent 写代码、另一个接续审查或补文档
- 把复杂任务拆解后并行派给多个 agent，自动汇总结果

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: 这个工具把它们拉进**同一个窗口**。
> L35: 三个进程、三种厂商的 CLI，跑在同一个目录里，靠文件交接，最后主持人汇总。
> L57: 需要 Python 3.8+，零依赖。

## 星数曲线

```mermaid
xychart-beta
    title "zzy35150310/agent-hub 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `68fb7749d472` · [字段定义](../../DATASET.md)*
