# Azure-Samples/Legacy-Modernization-Agents

⭐ 238 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Azure-Samples/Legacy-Modernization-Agents) · 组织维护

**用 AI 智能体将 COBOL 遗留系统迁移到 Java/C# 的框架**

开源迁移框架，使用 Microsoft Agent Framework 的多个 Agent（分析、逆向工程、业务逻辑抽取、转换）将 COBOL/CICS/Db2/JCL 遗留代码转换为 Java（Quarkus 或 Spring Boot）或 C# .NET。工作流为：本地 .NET 解析器解析 COBOL 并加载 Neo4j 图谱（无模型调用），再经 AI 端点执行站点方言教学、逆向工程与逐程序转换，结果记录于迁移数据库并在 Portal（Estate Mission Control、AST Explorer）中可视化。运行需 .NET SDK 10+、Docker Desktop（Neo4j）与已登录的 AI 端点（Azure、GitHub Copilot 或 OpenAI API Key）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 流水线：分析、逆向工程、业务逻辑抽取到 COBOL→Java/C# 转换
- 多 Provider 架构：Azure OpenAI、GitHub Copilot SDK、直连 OpenAI
- 确定性解析与 Neo4j 依赖图谱（rekt-full 不调用模型）
- Portal 提供 Estate Mission Control、AST Explorer 与转换波次规划

## 适用场景

- 将 COBOL/CICS 主机程序批量转换为 Java Quarkus 或 Spring Boot
- 迁移前扫描遗产代码库，生成程序、事务、表与数据存储的依赖图谱
- 用逆向工程生成业务规则、用途与术语表文档
- 教学站点专有 COBOL 方言以提升解析完整性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This open source migration framework was developed to demonstrate AI Agents capabilities for converting legacy code 
> L8: The migration uses Microsoft Agent Framework with a multi-provider architecture supporting **Azure OpenAI** (Respons

## 星数曲线

```mermaid
xychart-beta
    title "Azure-Samples/Legacy-Modernization-Agents 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 226 --> 239
    line [227, 230, 231, 232, 234, 235, 237, 238, 238]
```

2026-11-07 227 → 2026-12-07 238（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `cc0cd49797ec` · [字段定义](../../DATASET.md)*
