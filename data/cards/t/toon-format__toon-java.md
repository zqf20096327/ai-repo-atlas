# toon-format/toon-java

⭐ 167 · Java · MIT · 推送 2026-12-28 · [GitHub](https://github.com/toon-format/toon-java) · 组织维护

**TOON 格式的 Java 实现：为 LLM 上下文压缩 JSON 的序列化库**

JToon 是 TOON 序列化格式的社区 Java 实现，面向在 LLM 应用中传递结构化数据的开发者。提供 encode/decode 双向 API，支持 JSON 字符串与 Java 对象互转、统一数据的表格数组、键折叠、路径展开与严格校验，README 声称相比 JSON 减少 30-60% 的 token。内置 Jackson 注解支持与线程安全 ObjectMapper，自动归一化 Java 特有类型（日期时间、Optional、Stream 等）以保证 LLM 安全输出。要求 Java 21（main 分支）或 Java 17（2.0.x 维护分支），经 Maven Central 分发。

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

- encode/decode 双向转换，含 JSON 字符串直转与往返（round-trip）
- 表格数组与三种分隔符（逗号/制表符/管道）支持
- 自动归一化 LocalDateTime、Optional、Stream 等 Java 类型为 LLM 安全输出
- Jackson 注解支持与可配置解码限制（深度/数组大小/字符串长度）

## 适用场景

- 在 LLM 提示词中以更少 token 传递结构化数据
- Java 后端将 JSON 数据序列化为 TOON 格式喂给模型
- 解析模型返回的 TOON 格式数据并转回 JSON/Java 对象

## 场景标签

 · 领域:LLM 基础设施/数据格式

## 证据(README 行号)

> L10: Compact, human-readable serialization format for LLM contexts with **30-60% token reduction** vs JSON. Combines YAM
> L12: **Key Features:** Minimal syntax • TOON Encoding and Decoding • Tabular arrays for uniform data • Array length vali

## 星数曲线

```mermaid
xychart-beta
    title "toon-format/toon-java 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-13", "2026-12-19", "2026-12-30"]
    y-axis "stars" 163 --> 168
    line [164, 165, 166, 167, 167]
```

2026-12-01 164 → 2026-12-30 167（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0092803b596e` · [字段定义](../../DATASET.md)*
