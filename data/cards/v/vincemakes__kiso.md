# vincemakes/kiso

⭐ 100 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**可崩溃恢复的多端 agent 运行环境与终端编码 agent**

kiso 是一个 TypeScript 编写的 agent harness，核心约束是持久性：会话以追加式 JSONL 日志落盘，崩溃或 kill -9 后可从已提交前缀恢复，流式中断的回复重新生成、结果不明的命令交人工确认而非静默重跑。提供四档审批模式、后台任务、上下文压缩、项目级记忆与 .mjs 扩展（内置 MCP、skills、子 agent）。终端版用 npm 安装，浏览器版仅限本机，手机经 tailscale 远程访问；支持 DeepSeek、Claude、GPT、Z.ai、ChatGPT 订阅登录或自定义网关，每轮可切换模型。另有 SDK 供构建自己的 agent。不支持 Windows 与云端离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话持久化：崩溃/kill -9 后 kiso resume 从磁盘已提交前缀继续
- 四档审批模式与危险命令强制拒绝，审批规则可持久保存
- 任意模型接入：DeepSeek/Claude/GPT/Z.ai/ChatGPT 订阅/自定义网关，按会话选择
- 2,200 行内核上限、每会话 JSONL 日志、58 条 ADR，附 SDK（kiso-runtime/kiso-core）

## 适用场景

- 在终端跑长时间编码任务，电脑合盖或进程被杀后接着跑
- 让 agent 执行命令前按审批模式确认，限制破坏性操作
- 在手机上跟进、批准或中断家里电脑上的 agent 会话
- 基于 kiso-runtime 构建自己的持久化 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source agent that works on your own computer, with the model you choose.
> L96: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a type

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-26", "2026-12-31"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-12-02 98 → 2026-12-31 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e34b31812f5` · [字段定义](../../DATASET.md)*
