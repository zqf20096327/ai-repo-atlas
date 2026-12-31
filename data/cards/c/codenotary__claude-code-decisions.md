# codenotary/claude-code-decisions

⭐ 4 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/codenotary/claude-code-decisions) · 组织维护

**Claude Code 插件：展示代理自行做出的决策与等待用户的事项**

以 Claude Code 插件形式发布的会话透明工具：在提示框上方计数并经 /decisions 打开面板，分类列出代理自行做出的决策（偏离计划、选项取舍、评审结论）与等待用户处理的事项（需要回答、批准、登录等），并保留最近十条已解决记录。提供两种决策捕获模式：默认由 Claude Haiku 在每轮结束后判读；或为代理提供 record 工具自行记录。插件只做展示，不中断代理执行。安装走插件市场命令，另支持从本地克隆运行与测试。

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

- 面板分 Needs you / Decided by Agent / Settled 三类展示
- 决策标记为 off plan / choice / review 三种类型
- 两种捕获模式：Haiku 每轮判读（默认）或代理经 record 工具自记录
- 子代理条目附带来源子代理描述

## 适用场景

- 长会话中追踪 Claude Code 代理未经询问做出的取舍
- 复核子代理报告中容易被忽略的方向变更
- 集中处理代理等待的登录、密钥、批准等事项

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Claude Code plugin
> L8: **decisions** keeps those calls in view. A row above the prompt counts them, and `/decisions` opens a pane with ever

## 星数曲线

```mermaid
xychart-beta
    title "codenotary/claude-code-decisions 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `14c82eeb3e5d` · [字段定义](../../DATASET.md)*
