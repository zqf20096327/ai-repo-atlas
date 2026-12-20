# parratt-labs/foldback

⭐ 9 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/parratt-labs/foldback) · [官网](https://www.npmjs.com/package/foldback) · 个人维护

**无模型调用的 AI 聊天压缩库，供 agent 管理上下文窗口**

一个 npm 包（TypeScript，零依赖，Node 18+），用确定性规则代码在约 0.1 秒内压缩长对话：将历史拆分为带评分的行（文件路径、错误、命令等约五十项测量），生成含时间线、文件、命令、错误等分区的 digest，全文存入 archive 并提供 recall 工具供模型回查。适配 Vercel AI SDK、LangChain、OpenAI Agents SDK 三个框架，也可在自建循环中调用 fold/compact；测试使用 DeepSeek 与 Grok 作答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯规则压缩，无模型调用，结果确定可复现
- 提供 recall 工具，被折叠内容可被模型回读或搜索
- 适配 Vercel AI SDK / LangChain / OpenAI Agents SDK，支持 Claude Code 转录解析
- 保留 brief：新消息到达时逐字引用其相关的旧内容

## 适用场景

- 长 agent 编码会话超出上下文窗口时压缩历史
- 替代向模型发送全文生成摘要的压缩流程
- 解析并检索已有的 Claude Code 会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L36: ### In an agent framework
> L38: foldback plugs into the Vercel AI SDK, LangChain and the OpenAI Agents SDK. Before each model call it folds the cha
> L66: ### In your own loop

## 星数曲线

```mermaid
xychart-beta
    title "parratt-labs/foldback 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-16 7 → 2026-12-20 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9ad4b3b5cc54` · [字段定义](../../DATASET.md)*
