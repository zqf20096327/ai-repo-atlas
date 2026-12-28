# xg-gh-25/SwarmAI

⭐ 67 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xg-gh-25/SwarmAI) · [官网](https://github.com/xg-gh-25) · 个人维护 · 中文 README

**自进化 Agent OS：领域知识驱动云端并行执行并沉淀经验**

SwarmAI 定位为面向个人与团队的 Agent 操作系统，核心是围绕单一 Brain（DDD 形式的领域知识文档集）组织工作流：知识决定任务如何执行，任务可在本机或用户自有 AWS Hive 上并行运行；每次会话经 CDF（认知蒸馏流程）提炼教训回写 Brain，检索读取侧提供每轮上下文注入、FTS5/BM25 自动召回、cognition CLI 检索等入口。质量由 Gate-0/Gate-2 等确定性检查与专家评审把关，并以纠正率、重复错误率等指标衡量自治程度。桌面应用需 AWS Bedrock 访问 Claude 模型。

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

- 单 Brain 设计：DDD 文档集承载领域知识，七类三层本体以纯文本组织
- CDF 学习管线：会话结束自动提炼修正/决策/教训并核验入库
- Swarm Out 将任务分发到 AWS Hive 并行执行并回传经验
- 读取侧含 FTS5/BM25 召回、file:line 指针与 cognition CLI，无向量库

## 适用场景

- 让 Agent 团队在云端并行跑任务，减少人工盯守与审批
- 把个人纠正与决策沉淀为可复用的项目知识库
- 以确定性门禁和评审保障自主代码管线的交付质量

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **SwarmAI in one sentence:** it does the work by itself, in parallel on your own cloud machines, driven by one br
> L114: - You need an **AWS account** with access to Claude models on Amazon Bedrock: chat always runs on Bedrock. The set

## 星数曲线

```mermaid
xychart-beta
    title "xg-gh-25/SwarmAI 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-28"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-11-29 66 → 2026-12-28 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `eab8123e4790` · [字段定义](../../DATASET.md)*
