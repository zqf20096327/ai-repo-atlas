# daggerhashimoto/openclaw-nerve

⭐ 878 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的自托管 Web 控制台：语音、看板与运行监控**

以 Web 界面形式运行在 OpenClaw 网关前端的控制面板，本地或云端自托管部署。功能覆盖多 Agent 的统一控制面：会话树与子 Agent 检查、看板任务委派与审批流、cron 调度、工作区文件浏览与在线编辑、推到说话/唤醒词/本地 Whisper 转写与多 TTS 的语音交互，以及 token 用量、成本与上下文压力的可视化。前端 React 19，后端 Hono on Node.js，默认绑定 127.0.0.1，可启用密码认证后对外暴露。依赖 Node.js 22+、git 与 openclaw CLI 及一个 OpenClaw 网关。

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

- 多 Agent 单一控制面：工作区、子 Agent、记忆与技能按 Agent 隔离
- 语音输入：本地 Whisper 转写、唤醒词、多语言停止短语、四种 TTS 提供方
- 看板工作流：任务委派、提案收件箱、审批/退回评审循环
- 可观测性：token 用量、成本、上下文压力与 Claude Code/Codex 计划限额

## 适用场景

- 在浏览器里统一管理多个 OpenClaw Agent 的会话与任务
- 用看板给 Agent 派活并审批产出结果
- 通过语音与 Agent 对话并实时查看富输出（图表/地图/公式）
- 跟踪长任务运行中的 token 消耗与成本

## 场景标签

`工作流自动化` `LLM 可观测性` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L58: Run multiple agents from one place. Each agent can have its own workspace, subagents, memory, identity, soul, and s
> L182: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L192: OpenClaw remains the engine. Nerve gives it a cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 870 --> 879
    line [872, 871, 872, 871, 873, 874, 873, 874, 876, 878, 878]
```

2026-11-30 872 → 2026-12-29 878（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `06a6fd980db1` · [字段定义](../../DATASET.md)*
