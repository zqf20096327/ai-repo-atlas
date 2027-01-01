# duckbugio/flock

⭐ 454 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/duckbugio/flock) · [官网](https://roost.duckbug.io) · 组织维护 · 中文 README

**自托管聊天驱动的 AI 开发团队机器人：对话描述需求即产出 PR**

以 Go 编写、经 Docker 镜像分发的自托管机器人：在 Telegram/VK/LO 聊天中描述功能，由五个 Claude Code 子代理（planner→coder→tester→reviewer→arbiter）在分支上规划、实现、测试、评审并开出 PR，每个聊天使用独立沙箱工作区。支持 Claude Pro/Max 订阅令牌或 Anthropic API key 认证，提供运行后自检、/goal 独立评审、定时任务、CI watch 四种可选自治循环（每聊天有每日预算与成本上限），并含 Telegram Secretary Mode 代回复（需审批或自动发送）。托管区域需在 Anthropic 支持地区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 Claude Code 子代理组成的开发流水线（planner/coder/tester/reviewer/arbiter）
- Telegram/VK/LO 三种传输适配器共用同一核心，每聊天独立沙箱工作区
- 四种自治循环：运行后自检、/goal 独立评审、/schedule 定时任务、CI watch
-  Secretary Mode 代回复，支持审批（Send/Discard）或自动发送

## 适用场景

- 在聊天里描述功能，让机器人在分支上实现并开出 PR 供合并
- 用 /goal 设定验收标准，让独立评审循环驱动团队直至达标
- 微服务仓库中跨多个服务协调分支与 PR
- 让 bot 代替回复私人聊天消息，并由主人审批草稿

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Run a Claude Code AI dev team on your server and drive it from chat.** Describe a feature in Telegram, VK or LO; 
> L135: - **The conversation is the task source** — describe what you want in chat and review the PR that comes back; the 
> L152: The five subagents — **planner → coder → tester → reviewer → arbiter** — run as native Claude Code subagents in `c

## 星数曲线

```mermaid
xychart-beta
    title "duckbugio/flock 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2027-01-01"]
    y-axis "stars" 452 --> 455
    line [454, 453, 454, 454]
```

2026-12-03 454 → 2027-01-01 454（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ebf5003791c2` · [字段定义](../../DATASET.md)*
