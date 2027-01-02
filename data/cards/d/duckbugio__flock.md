# duckbugio/flock

⭐ 454 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/duckbugio/flock) · [官网](https://roost.duckbug.io) · 组织维护 · 中文 README

**自托管聊天机器人：从 Telegram/VK/LO 驱动 Claude Code 开发团队产出 PR**

以 Go 编写、以预构建 Docker 镜像分发的自托管机器人：用户在 Telegram、VK 或 LO 聊天中描述功能，bot 调用 Claude Code 的五个子代理（planner→coder→tester→reviewer→arbiter）在隔离工作区分支上规划、实现、测试、评审并开出 PR。支持 Claude Pro/Max 订阅令牌或 Anthropic API Key 两种认证；提供自动验证、/goal 独立评估器、/schedule 定时任务与 CI watch 四种可选自治循环，均带停止条件与每日预算限制。每个聊天对应独立沙箱工作区。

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

- 五个 Claude Code 子代理组成的开发流水线，每个聊天独立沙箱工作区
- 四种自治循环：运行后自验证、/goal 评估器、/schedule 定时任务、CI watch
- Telegram/VK/LO 三种传输适配器共用同一核心
- 可用 Claude Pro/Max 订阅令牌认证，无按 token 计费

## 适用场景

- 在聊天里描述功能需求，bot 自动开分支实现并提交 PR
- 让 bot 轮询 CI 状态并在构建失败时自动返修
- 通过 Telegram Secretary Mode 让 AI 代拟并审批回复

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L12: **Run a Claude Code AI dev team on your server and drive it from chat.** Describe a feature in Telegram, VK or LO; 
> L154: The five subagents — **planner → coder → tester → reviewer → arbiter** — run as native Claude Code subagents in `c

## 星数曲线

```mermaid
xychart-beta
    title "duckbugio/flock 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 452 --> 455
    line [453, 454, 454]
```

2026-12-04 453 → 2027-01-02 454（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5cbf9828a191` · [字段定义](../../DATASET.md)*
