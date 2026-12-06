# toon-format/toon-java

⭐ 165 · Java · MIT · 推送 2026-12-05 · [GitHub](https://github.com/toon-format/toon-java) · 组织维护

**面向 Java 开发者的 TOON 格式编码/解码库，压缩 LLM 上下文 token**

TOON 序列化格式的 Java 实现（社区驱动），在 Java 对象/JSON 字符串与 TOON 字符串之间双向转换，供 LLM 上下文使用并声明相比 JSON 减少 30-60% token。支持表型数组、数组长度校验、Jackson 注解、null 安全，提供 encode/decode/decodeToJson 等 API 与缩进/分隔符/扁平化等选项，兼容 TOON 规范 4.4.0。main 分支要求 Java 21，Java 17 用户需使用 java17 维护分支（2.0.x），通过 Maven Central 或手动下载 JAR 分发。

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

- Java 对象、JSON 字符串与 TOON 格式的双向编码/解码 API
- 统一数据的表型数组与数组长度校验
- 完整 Jackson 注解支持与可插拔 ObjectMapper 配置
- 声明 100% 符合 TOON 规范 4.4.0，CI/CD 强制一致性检查

## 适用场景

- Java 后端向 LLM 传递结构化数据时压缩 token
- 解析 LLM 返回的 TOON 格式字符串还原为 Java 对象
- 在 Jackson 项目中序列化对象为紧凑文本格式

## 场景标签

 · 领域:LLM 基础设施/数据格式

## 证据(README 行号)

> L10: Compact, human-readable serialization format for LLM contexts with **30-60% token reduction** vs JSON. Combines YAM
> L124: |`encode(Object)`|`String`|Java Object → TOON|
> L287: This project is 100% compliant with TOON specification 4.4.0 Release conformance enforced on CI/CD.

## 星数曲线

```mermaid
xychart-beta
    title "toon-format/toon-java 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02", "2026-12-06"]
    y-axis "stars" 159 --> 166
    line [160, 163, 164, 165, 165]
```

2026-11-06 160 → 2026-12-06 165（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb9cef4b7dfc` · [字段定义](../../DATASET.md)*
