# xg-gh-25/SwarmAI

⭐ 67 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xg-gh-25/SwarmAI) · [官网](https://github.com/xg-gh-25) · 组织维护 · 中文 README

**面向开发者的自进化 Agent OS：领域知识驱动并行自治执行**

SwarmAI 定位为自治工程操作模型的可执行参考实现：用户设定目标，由 Brain（以普通文件组织的领域知识，含七类三层的轻量本体）决定工作方式，Swarm Dispatch 将任务拆分并派发到本机 SSH 或 AWS 上的 Hive 并行执行，合并前经测试与审查把关，每次会话通过 CDF（认知蒸馏流程）把经验写回 Brain。支持 Slack/邮件/GitHub 等接入的 Bots、Chat and Canvas、macOS 计算机操作与语音。质量与安全通过确定性检查和危险操作门控约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Brain：六节结构的领域知识文件，含分类×关系的轻量本体，无图数据库
- Swarm Out：任务并行派发到 SSH 机器或 AWS Elastic Workers/EC2 Hive
- CDF：会话结束后自动蒸馏经验回写 Brain，并做事实校验
- 检索采用 keyword/FTS5/BM25，不依赖向量库

## 适用场景

- 让代理自治并行完成代码开发与测试，减少人工逐步审批
- 沉淀团队领域知识与纠错经验，跨任务复用判断
- 通过 Bots 自动处理 Slack、邮件、代码审查等日常事务
- 在自有 AWS 账户内扩展并行执行环境

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: > **SwarmAI in one sentence:** it does the work by itself, in parallel on your own cloud machines, driven by one br
> L106: **Swarm Out** sends one sentence of work to a Hive and brings everything home. SwarmAI picks the machine: your own
> L123: |**Automatic recall**|Relevant Library knowledge and past sessions (keyword / FTS5 / BM25, no vector store), at se

## 星数曲线

```mermaid
xychart-beta
    title "xg-gh-25/SwarmAI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-12-03 66 → 2027-01-02 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `d307dcf75e6a` · [字段定义](../../DATASET.md)*
