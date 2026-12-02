# confluentinc/agent-skills

⭐ 67 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/confluentinc/agent-skills) · 组织维护

**为开发者编码助手提供 Kafka/Flink 流处理开发技能集**

Confluent 维护的 AI agent 技能仓库，供编码助手（如 Claude、Cursor）加载后在数据流应用开发中提供引导与代码生成。技能覆盖 12 个方向：Flink UDF 开发、Schema Registry 迁移与 PII 标注、Kafka Streams 架构调试、Java/Python Kafka 客户端脚手架、Confluent Cloud 上的 CDC/Tableflow、Flink SQL 方言陷阱排查、MSK 迁移评估、云提供商集成、技能审计/创建工具及只读调优建议。支持 Claude 插件市场、skills CLI、IBM Bob 手动复制三种安装方式。README 提示技能输出依赖底层语言模型，需开发者审查测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个技能覆盖从 Kafka 客户端脚手架到 Flink SQL 调试、CDC 管道与 MSK 迁移评估
- 支持 Claude 插件市场、npx skills CLI 与 IBM Bob 三种安装路径
- 含技能治理工具：confluent-skill-reviewer 按 agentskills.io 规范审计、skill-creator 创建新技能
- tuning-advisor 以只读方式检查 broker/client 配置并给出调优差异（advisory-only）

## 适用场景

- 让编码助手生成带 Schema Registry 集成的 Kafka 生产者/消费者项目
- 在 Confluent Cloud 上编写和调试 Flink SQL 时获得方言边界提示
- 评估并规划从 AWS MSK 迁移到 Confluent Cloud
- 为 Confluent 环境创建并测试自定义 agent 技能

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A collection of AI skills for developing data streaming applications and pipelines with Confluent. These skills help
> L44: This repository includes the following skills:
> L58: |**confluent-skill-creator**|Create new Confluent-specific skills that are tested against real Confluent environmen

## 星数曲线

```mermaid
xychart-beta
    title "confluentinc/agent-skills 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-22", "2026-12-02"]
    y-axis "stars" 58 --> 68
    line [59, 60, 59, 64, 65, 66, 67, 67]
```

2026-10-30 59 → 2026-12-02 67（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c299b3d52a1a` · [字段定义](../../DATASET.md)*
