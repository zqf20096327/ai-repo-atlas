# code-yeongyu/oh-my-openagent

⭐ 71,674 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/code-yeongyu/oh-my-openagent) · [官网](https://omo.dev) · 个人维护

**终端 AI 编码 Agent：一个命令完成研究、写码、验证**

OmO 提供单一 `omo` 命令，将任务（调研、演示文稿、前后端与代码）交给内置 agent 引擎完成；运行在自研的 senpi（pi 的 fork）上。关键机制包括：`ultrawork` 关键词触发先读代码库再规划验证的流程，`mass ulw` 将任务拆为多 agent 有向图并行执行并按任务路由模型；记忆系统以 markdown 文件 git 仓库存储，由低成本模型旁路提醒主 agent；支持 /thinking、/resume、/sessions 等会话控制，并提供从 OpenCode 迁移的 `omo setup` 与 `omo doctor`。安装走官方安装脚本，npm 旧包停留在 5.1.164。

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

- `mass ulw` 将任务拆为多 agent 图，按任务路由模型并行执行
- 记忆系统以 markdown 文件 git 仓库存储，由低成本模型旁路提醒主 agent
- /login 支持登录 Claude、ChatGPT、Kimi、GLM 订阅，每模型配套专属系统提示词
- 从 OpenCode/LazyCodex 迁移：omo setup 迁移密钥、MCP 服务器与技能，omo doctor 检查可用性

## 适用场景

- 在项目目录用自然语言描述任务，让 agent 读码、规划并实现
- 多源深度研究并产出报告或演示文稿
- 不愿手工做的大型代码迁移拆给并行 agent 图
- 复用已有 Claude/ChatGPT/Kimi/GLM 订阅驱动编码 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L30: OmO is one `omo` command that turns your tokens into finished work: research across ten thousand sources, a deck pe
> L55: **Hundreds of agents, one keyword.** Type `mass ulw` and the whole job becomes a graph of agents: deep research ove

## 星数曲线

```mermaid
xychart-beta
    title "code-yeongyu/oh-my-openagent 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 71188 --> 71718
    line [71232, 71280, 71307, 71328, 71332, 71338, 71353, 71429, 71464, 71490, 71502, 71514, 71528, 71531, 71569, 71574, 71592, 71605, 71622, 71621, 71631, 71630, 71636, 71656, 71650, 71672, 71674]
```

2026-12-02 71,232 → 2026-12-31 71,674（+442）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `f4ff6e54cf76` · [字段定义](../../DATASET.md)*
