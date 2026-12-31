# lanlan0811/tianshu-mcp

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/lanlan0811/tianshu-mcp) · [官网](https://lanaiw.top) · 个人维护 · 中文 README

**为天枢宿主编排外部 AI-Agent 并做客观验收的 MCP server**

以 MCP stdio server 形态运行，提供 8 个工具：向外部 AI-Agent（如 Codex、Kimi Code 等桌面/CLI agent）派发开发任务，并基于动工前的 git 基线做命令检查、代码分析与可选视觉比对的客观验收；验收不通过时把失败原因解析为可执行动作喂回 agent 自动返修。调度侧提供队列、并发闸、状态机、取消与幂等重试。面向使用天枢（TUI/GUI）等 MCP 宿主的开发者。需 Node.js ≥20，不保存任何 API key，日志台 GUI 为独立交付的本地只读应用。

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

- 8 个 MCP 工具：派单/轮询/等待/验收/管理，异步契约长任务不卡 tools/call
- 客观验收 fail-closed：相对 git 基线做命令检查与代码分析，拦住「假绿」
- 失败返修闭环：结构化修复指令喂回同一 agent，轮次耗尽转人工裁决
- 五个 GUI 执行面经 CDP 驱动桌面 agent，细粒度事件流区分干活与卡住

## 适用场景

- 在天枢里派发开发任务给 Codex 等桌面 agent 并自动验收
- 让 agent 交付必须以运行时证据为准，杜绝自述式「已完成」
- 长任务异步派单后阻塞等待停点，回合驱动调用无需自行轮询
- 对 UI 类改动做截图基准的视觉验收与两阶段批准

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L41: > **tianshu-mcp** 是被 **天枢（Tianshu）** 当作标准 MCP server 接入的编排层。天枢是总指挥与用户交互面，本 server 承担三件事：**调度**（队列 / 并发闸 / 状态机 / 取消）
> L43: > 它要回答的核心问题是：**Agent 说「做完了」，谁来证明真的做完了。** 为此「完成」必须有运行时证据，验收不合格自动生成修复计划并返修，轮次耗尽则交由天枢裁决。

## 星数曲线

```mermaid
xychart-beta
    title "lanlan0811/tianshu-mcp 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-13", "2026-12-31"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-31 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cf7cbbf61dd3` · [字段定义](../../DATASET.md)*
