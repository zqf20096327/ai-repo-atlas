# xg-gh-25/SwarmAI

⭐ 66 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/xg-gh-25/SwarmAI) · [官网](https://github.com/xg-gh-25) · 个人维护 · 中文 README

**自主运行并自我进化的 Agent 操作系统：领域知识驱动并行任务**

以「单一大脑（Brain）」为核心的 Agent OS：每个项目一个 Brain，以 DDD 文档集保存领域知识并驱动工作决策；任务通过 Swarm Out 分发到本地或多台 AWS Hive 并行自主执行；会话结束后由 CDF 学习管线将纠错、决策、教训沉淀回知识库。知识层为轻量本体（分类×关系）纯文本存储，检索用 FTS5/BM25，无向量库。面向希望减少人工盯守与重复纠错的开发者与工程团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Brain 六段结构统一管理项目领域知识，知识在会话间复用
- CDF 认知蒸馏管线自动从会话提取教训并校验入库
- Swarm Out 将任务并行分发到 AWS Hive 并全程跟跑到交付
- 自动召回用 FTS5/BM25，不依赖向量数据库

## 适用场景

- 让多个 agent 并行处理任务而无需逐个盯守审批
- 把项目踩坑与决策沉淀为可复用的团队知识
- 自动化代码交付管线并附带确定性质检门禁

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: 2. **Autonomous, in parallel, in the cloud.** Work runs to the end on its own, on your machine or on several **Hive
> L114: - You need an **AWS account** with access to Claude models on Amazon Bedrock: chat always runs on Bedrock. The set

## 星数曲线

```mermaid
xychart-beta
    title "xg-gh-25/SwarmAI 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-08", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03"]
    y-axis "stars" 53 --> 67
    line [54, 55, 60, 62, 63, 64, 65, 66, 66]
```

2026-10-31 54 → 2026-12-03 66（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c85a65a7ecb3` · [字段定义](../../DATASET.md)*
