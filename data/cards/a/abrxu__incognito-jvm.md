# abrxu/incognito-jvm

⭐ 4 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/abrxu/incognito-jvm) · 个人维护

**JVM 库：提示词发送给 AI 模型前对敏感数据做假名化**

面向 Java/Spring Boot/Quarkus 开发者的隐私处理库，在提示词送入 AI 模型前将敏感值替换为带类型的令牌，映射保留在应用本地，可在作用域内恢复选定值。检测机制分三层：注解标注已知字段（无需模型）、本地正则规则（含西语规则可选开启）、可选本地 ONNX 模型（支持巴西葡语和英语）。提供受保护的 Spring AI 客户端，要求对候选消息整体做本地审查后才派发，零匹配或审查拒绝时停止发送。README 声明检测可能漏检，嵌入、检索、日志等路径不在保护范围内；当前需从源码构建，尚未发布到 Maven Central。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 敏感值替换为带类型令牌，映射保留在应用本地并支持作用域内恢复
- 三种检测层：注解标注字段、本地规则、可选本地 ONNX 模型（PT-BR/英语）
- 受保护 Spring AI 客户端要求整段候选消息本地审查后才派发
- 提供 Spring Boot starter、Spring AI 适配器与 Quarkus 扩展

## 适用场景

- 发送提示词前对含个人数据的文本做假名化
- 已知业务字段（客户名、邮箱、税号）直接标注令牌无需模型
- 用户自由输入的文本用本地规则或 ONNX 模型检测敏感片段
- 流式与多轮对话场景下控制派发前的本地审查策略

## 场景标签

 · 领域:数据隐私/LLM 基础设施

## 证据(README 行号)

> L7: **Replace sensitive values with typed tokens before sending a prompt to an AI model.** Incognito JVM keeps the mappi
> L100: Local rules and optional ONNX models find sensitive spans in free text. The guarded Spring AI client requires your

## 星数曲线

```mermaid
xychart-beta
    title "abrxu/incognito-jvm 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `250a70054947` · [字段定义](../../DATASET.md)*
