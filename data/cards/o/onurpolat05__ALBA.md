# onurpolat05/ALBA

⭐ 25 · Shell · MIT · 推送 2026-11-03 · [GitHub](https://github.com/onurpolat05/ALBA) · 个人维护

**把 Claude Code 变成带持久记忆的个人 AI agent**

基于 bash 脚本与 markdown 文件构建的 Claude Code 配置模板：通过 7 问交互式 /setup 生成个性化 agent 系统，包含三级持久记忆（state/knowledge/projects）、9 个技能、6 个事件 hook 与跨会话自我改进机制（错误记录、模式提炼、偏好更新）。CLAUDE.md 保持在 200 行内并通过渐进式加载节省上下文。要求 Claude Code v2.1.218+、Git 与 jq，支持 Windows（Git Bash 或 WSL2）。不改动 Claude Code 本体，仅提供配置层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话的三级文件持久记忆，Git 追踪、可读、零依赖
- 9 个技能（/start /end /research /reflect 等）与 6 个自动化 hook
- 错误与经验自动记录，/reflect 做跨会话模式分析
- templates/ 单一来源同步示例，tools/doctor.sh 做配置健康检查

## 适用场景

- 让每日工作上下文与优先级跨会话延续，不必每次重新交代
- 为开发者、PM、研究者、创始人等不同角色生成专属 agent 配置
- 自动拦截破坏性 bash 命令并记录失败调用以发现模式
- 用 /weekly-review 做周度复盘与下周规划

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: ALBA transforms Claude Code into a **personal AI agent** that remembers your priorities, learns from your mistakes,
> L12: **10-minute interactive setup. No package manager, no build step, nothing to keep running — bash scripts and markdo
> L231: - **Claude Code v2.1.218 or later, v2.1.295 or later recommended.** Verified against v2.1.317. On older versions t

## 星数曲线

```mermaid
xychart-beta
    title "onurpolat05/ALBA 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-20 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7d6142491104` · [字段定义](../../DATASET.md)*
