# dogbro2/durable-pi

⭐ 14 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dogbro2/durable-pi) · 个人维护 · 中文 README

**自架在 Cloudflare 免费套餐上的多用户 AI agent 工作台**

由一个 Cloudflare Worker 加每用户一个 Durable Object 构成的自托管工作台：agent 任务先持久化后执行，浏览器关闭后 cron 与 goal 模式继续运行；每用户独立空间（邀请码管理、数据隔离）、FTS5 中文 bigram 分词的知识库检索、自有域名下的只读分享页、12 个技能的审计门（拦截 Python/shell/未声明网络调用）、26 个内置工具（含 MCP、并行子代理、QuickJS 沙箱）。模型端点需用户自行配置，无内置 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务先持久化后执行，Durable Object 重启后继续运行
- 每用户 FTS5 知识库，可选 Workers AI 或 OpenAI 兼容 embedding 做向量检索
- 12 个技能装前确定性审计，阻止 Python/shell/二进制/未声明网络调用
- 26 个内置工具：web 搜索、MCP、分享链接、并行子代理、QuickJS codemode

## 适用场景

- 在自己的 Cloudflare 账号部署一个多用户 AI 工作台
- 团队按邀请码隔离使用，各自拥有会话、文件与知识库
- 把 agent 生成的报告一键发布为自有域名上的只读分享页
- 导入 Markdown/文本/URL 构建中文优先的个人知识库

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: ### Your own multi-user AI workspace, on Cloudflare's free tier.
> L43: - **A durable agent, not a chat shell.** Work is persisted before it runs. Restart the Durable Object and it contin
> L46: - **A knowledge base that answers first.** Per-user FTS5 index with Chinese bigram tokenization and bm25. The top 3

## 星数曲线

```mermaid
xychart-beta
    title "dogbro2/durable-pi 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-15", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-11-30 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0feb342147d6` · [字段定义](../../DATASET.md)*
