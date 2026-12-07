# code-yeongyu/oh-my-openagent

⭐ 71,338 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/code-yeongyu/oh-my-openagent) · [官网](https://omo.dev) · 个人维护 · 中文 README

**单命令编码 Agent 工具：用关键词调度多智能体完成开发任务**

OmO 提供单一 `omo` 命令的终端 Agent，用于代码编写、研究与文档生成等开发任务。核心机制包括：`ultrawork`/`mass ulw` 关键词触发任务分解为多智能体图并行执行，每个子任务可使用不同模型；以 git 仓库中的 markdown 文件存放记忆系统；`/login` 支持 Claude、ChatGPT、Kimi、GLM 订阅登录，各模型内置定制系统提示词；技能按需加载；提供 `/resume`、`omo doctor` 迁移自 OpenCode 的配置。限制：官方未与所提模型项目关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,330 位贡献者
- 涨星:近 1 天 **+46**(自 20261016 起算)
- 安装:npm 包 `omo-ai` 月下载 37,229
- 平台:WINDOWS · 协议:OPENAI-API / MCP

## 能力要点

- `mass ulw` 关键词将任务分解为多智能体图并行执行，各部分选用适配模型
- 记忆系统以 git 仓库 markdown 文件存储，由低成本模型辅助主 Agent 避免重复错误
- `/login` 支持 Claude、ChatGPT、Kimi、GLM 订阅，模型自带调优系统提示词
- 提供 `omo setup` 从 OpenCode 迁移 provider 密钥、MCP 服务器与技能

## 适用场景

- 在终端用自然语言描述任务让 Agent 规划并编写代码
- 把复杂任务拆成多个子智能体并行执行并逐步校验
- 从 OpenCode/LazyCodex 迁移已有 provider 配置与技能

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L30: OmO is one `omo` command that turns your tokens into finished work: research across ten thousand sources, a deck pe
> L55: **Hundreds of agents, one keyword.** Type `mass ulw` and the whole job becomes a graph of agents: deep research ove

## 星数曲线

```mermaid
xychart-beta
    title "code-yeongyu/oh-my-openagent 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 70203 --> 71441
    line [70306, 70783, 70826, 70845, 70881, 70892, 70911, 70922, 70951, 70979, 70995, 71005, 71029, 71047, 71061, 71085, 71114, 71139, 71160, 71169, 71188, 71232, 71280, 71307, 71328, 71332, 71338]
```

2026-11-07 70,306 → 2026-12-07 71,338（+1,032）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `cd71df9fac93` · [字段定义](../../DATASET.md)*
