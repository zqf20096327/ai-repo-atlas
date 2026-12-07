# toon-format/toon-java

⭐ 165 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/toon-format/toon-java) · 组织维护

**面向 LLM 上下文的 TOON 序列化格式 Java 实现**

JToon 是 TOON 格式的 Java 实现库，提供 Java 对象与 TOON 字符串之间的双向编码/解码（含 JSON 字符串直接转换），用于以更少 token 序列化 LLM 上下文数据。支持统一数据的表格数组、数组长度校验、自定义缩进与分隔符（COMMA/TAB/PIPE）、键折叠与路径展开等选项，并提供 Jackson 注解支持与自定义 ObjectMapper 配置入口。要求 Java 17 或 21，3.0.0 起仅支持 Java 21；通过 Maven Central 或 GitHub Releases JAR 分发，基于 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 encode/decode/encodeJson/decodeToJson 双向转换 API
- 支持表格数组、数组长度校验与三种分隔符（COMMA/TAB/PIPE）
- 支持 Jackson 注解与自定义 ObjectMapper 配置
- 声明 100% 符合 TOON 规范 4.4.0，CI/CD 强制一致性检查

## 适用场景

- 在 Java 应用中把对象序列化为低 token 占用的 LLM 上下文
- 将现有 JSON 数据转换为 TOON 格式再传给模型
- 解析模型或其他系统输出的 TOON 数据并转回 Java 对象

## 场景标签

 · 领域:LLM 基础设施/数据处理

## 证据(README 行号)

> L10: Compact, human-readable serialization format for LLM contexts with **30-60% token reduction** vs JSON. Combines YAM
> L124: |`encode(Object)`|`String`|Java Object → TOON|
> L287: This project is 100% compliant with TOON specification 4.4.0 Release conformance enforced on CI/CD.

## 星数曲线

```mermaid
xychart-beta
    title "toon-format/toon-java 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-12-02", "2026-12-07"]
    y-axis "stars" 159 --> 166
    line [160, 163, 164, 165, 165]
```

2026-11-07 160 → 2026-12-07 165（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ffa816c7af46` · [字段定义](../../DATASET.md)*
