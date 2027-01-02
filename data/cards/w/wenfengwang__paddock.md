# wenfengwang/paddock

⭐ 134 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/wenfengwang/paddock) · [官网](https://docs.paddockai.dev) · 组织维护

**以 git 仓库驱动的常驻自改进 agent 运行平台**

Paddock 将 Claude Code、Codex、Pi 等编码 agent 作为长驻进程运行，每个 agent 拥有独立沙箱、记忆与 git 历史；agent 本体是一个 .paddock git 仓库，通过提交指令、技能、触发器实现自改进，平台校验每次提交并在无法启动时回滚。事件（webhook、Slack、cron、告警）唤醒 agent，支持模板批量创建、SDK/HTTP API 管理与会话流式推送。单二进制运行于 macOS/Linux，也可 Docker 部署；本地服务器默认无沙箱隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 即 git 仓库：自编辑指令/技能/触发器，提交即生效并可回滚
- 事件驱动常驻：webhook、Slack、告警、cron 唤醒，崩溃后恢复不丢消息
- E2B、InstaBox 或 SSH 自有机器三种沙箱选择
- TypeScript/React/Go 多语言 SDK 与 HTTP API，会话可流式接入自建 UI

## 适用场景

- 让编码 agent 后台长驻处理 webhook/告警/cron 触发的任务
- 从版本化模板批量生成并管理一组 agent
- 在自己的产品中嵌入 agent 会话的实时流式界面

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: ### The open-source platform for building self-improving, always-on agents at scale.
> L9: Run Claude Code, Codex or Pi as long-lived agents, each with its own sandbox, memory and git history.
> L100: **Make it yours.** Write your own template, publish versions of it, and create as many agents from it as you need.


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `91a5082bc4ab` · [字段定义](../../DATASET.md)*
