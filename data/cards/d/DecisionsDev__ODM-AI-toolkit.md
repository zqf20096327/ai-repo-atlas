# DecisionsDev/ODM-AI-toolkit

⭐ 11 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/DecisionsDev/ODM-AI-toolkit) · 组织维护

**让 AI 助手按规范生成 IBM ODM 决策服务的技能包**

以 Agent Skills 格式提供的 ODM Designer 技能，可加载于 Claude、IBM Bob 及其他支持该格式的 agent。它从政策文档或描述生成可在 ODM Rule Designer 打开的完整 Decision Service（Java XOM、BOM、词汇表、BAL 规则、决策表、ruleflow、部署配置），也可在不改动既有结构的前提下演化已有规则项目。内置 odm CLI（odm.jar）负责脚手架、最佳实践检查、规则依赖分析与构建，任务完成的判据是规则编译器输出 BUILD SUCCESS。需要与 ODM 版本匹配的 JDK（17 或 21），规则编译器在首次使用时安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从规格生成完整可部署的 ODM Decision Service，或演化既有规则项目
- odm CLI 生成 .ruleproject/.rfl/.dop 等文件并执行最佳实践检查
- 以规则编译器 BUILD SUCCESS 作为任务完成判据
- 兼容开放 Agent Skills 格式，支持 Claude 与 IBM Bob

## 适用场景

- 把政策文档转成可读可测试的业务规则项目
- ODM 开发者跳过样板代码与构建错误
- 架构师保证团队项目的规则设计一致性

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: The ODM AI Toolkit gives your AI assistant the expertise of an IBM ODM developer. Its **ODM Designer skill** works i
> L43: - **The `odm` CLI** (`odm.jar`): scaffolds, checks, builds and exports rule projects. It needs only a JDK.

## 星数曲线

```mermaid
xychart-beta
    title "DecisionsDev/ODM-AI-toolkit 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-21 11 → 2026-12-25 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9ce31cdcf8a4` · [字段定义](../../DATASET.md)*
