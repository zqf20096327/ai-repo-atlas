# bytedance/deer-flow

⭐ 86,186 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bytedance/deer-flow) · [官网](https://deerflow.tech) · 组织维护 · 中文 README

**开源超级 Agent 运行环境：自动化研究、编码与内容创作**

DeerFlow 是字节跳动开源的 long-horizon SuperAgent harness，编排子 Agent、记忆与沙箱执行，配合技能、工具与消息网关处理从数分钟到数小时的多步任务。基于 LangGraph 与 LangChain 构建，内置文件系统、长期记忆、上下文压缩、定时任务，支持 MCP 服务器、RAGFlow 私有知识检索、IM 渠道接入与 GitHub 事件驱动。通过 Web UI、TUI 与 Python 客户端交互，模型层与实现 OpenAI 兼容 API 的任意 LLM 配合。安全声明指出其可执行命令并读写文件，默认面向本地可信环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 2,457 位贡献者
- 涨星:近 1 天 **+72**(自 20261016 起算)
- 安装:npm 包 `@minimax-ai/code` 月下载 57,110
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 编排子 Agent、记忆与沙箱的 SuperAgent harness，基于 LangGraph/LangChain
- 内置文件系统、长期记忆、技能扩展与沙箱感知执行
- 支持 MCP 服务器、RAGFlow 检索、IM 渠道与 GitHub webhooks
- 模型无关：兼容任何 OpenAI-compatible API 的 LLM

## 适用场景

- 让 Agent 自动完成深度研究并生成报告或幻灯片
- 用沙箱环境让 Agent 编写并执行数据处理流水线
- 通过飞书/Slack 等消息渠道接入团队工作流
- 基于技能扩展定制自己的多步自动化任务

## 场景标签

`Agent 框架` `多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L10: DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) is an open-source **super agent harness
> L100: DeerFlow 2.0 is no longer a framework you wire together. It's a super agent harness — batteries included, fully ex
> L94: DeerFlow started as a Deep Research framework — and the community ran with it. Since launch, developers have pushed

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/deer-flow 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 84197 --> 86366
    line [84377, 85138, 85224, 85252, 85284, 85319, 85341, 85370, 85406, 85448, 85494, 85529, 85550, 85582, 85614, 85707, 85804, 85856, 85880, 85902, 85955, 86019, 86062, 86102, 86135, 86166, 86186]
```

2026-11-07 84,377 → 2026-12-07 86,186（+1,809）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9000cb4c488c` · [字段定义](../../DATASET.md)*
