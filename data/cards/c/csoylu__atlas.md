# csoylu/atlas

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/csoylu/atlas) · 个人维护

**本地运行的 AI agent 团队看板编排引擎**

以 TypeScript/Node 构建的 AI agent harness：一组具名 agent 在看板上协作，各自拥有角色、模型、工具集、工作目录与记忆；支持卡片阻塞提问、审核交接、triage 拆分与父子卡依赖，附 cron 调度、版本化 artifacts、SQLite WAL 崩溃恢复与 fail-closed 沙箱。macOS 提供 Electron 桌面应用与本地语音助手（Whisper + Supertonic），亦可在 VPS 上以服务器模式经浏览器使用。需 Node 24+，无插件与技能商店机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 看板协作：triage 拆分、审核交接、父子卡门控
- 崩溃安全：单 Node 进程 + SQLite（WAL），重启后恢复中断的运行
- 多模型接入：Anthropic API 密钥故障转移、Claude/ChatGPT 订阅 OAuth、Ollama 本地模型
- 本地语音助手（Mac）：sherpa-onnx 运行 Whisper large-v3-turbo 与 Supertonic

## 适用场景

- 在本地机器上让一个小型 agent 团队按看板推进日常任务
- 用自己的模型订阅跑定时 prompt 与后台工作流
- 在 VPS 上部署带密码登录与加密密钥存储的 agent 服务器

## 场景标签

`多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: An opinionated AI agent harness. A small team of agents works off a kanban board, on your own subscriptions and
> L16: - **Agents.** Named agents, each with a role, a model, a tool set, a working directory and its own memory. Chat wit
> L49: - **Local models.** Atlas starts and supervises Ollama (and offers to install it with Homebrew), and pulls models

## 星数曲线

```mermaid
xychart-beta
    title "csoylu/atlas 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `70f8d963138a` · [字段定义](../../DATASET.md)*
