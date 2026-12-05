# blackwell-systems/gcf

⭐ 64 · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/blackwell-systems/gcf) · [官网](http://www.gcformat.com/) · 组织维护 · 中文 README

**面向 LLM agent 的结构化数据序列化格式与多语言编解码 SDK**

GCF 是一种用于结构化数据的文本序列化格式，定位为在 agent 循环中跨模型边界传递上下文的线上格式。提供 generic 与 graph 两种编码档案，支持 JSON/YAML/TOML/CSV/MessagePack 的互转与无损往返解码，并具备会话级去重与增量编码机制以降低多轮调用的 token 开销。以 Python/TypeScript/Go/Rust/Swift/Kotlin/.NET 七个 SDK 及 MCP 代理、编辑器插件等形式分发，规范版本 v3.6.0 Stable，声明零运行时依赖、Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种语言 SDK，均声明零运行时依赖
- 支持 JSON/YAML/TOML/CSV/MessagePack 与 GCF 的互转解码
- graph 档案用本地 ID（@0）替代完整标识符引用
- 提供 gcf-proxy 包装现有 MCP 服务器，含会话去重与流式编码

## 适用场景

- 在 agent 多轮调用中压缩重复传递的结构化上下文
- 让 MCP 服务器以更少 token 传输工具返回的数据
- 编码代码图谱、知识图谱等节点-边结构数据供模型读取

## 场景标签

 · 领域:LLM 基础设施/数据序列化

## 证据(README 行号)

> L10:  The AI-native wire format for structured data. Built for the agentic loop.
> L35: Or wrap any existing MCP server with zero code changes:
> L171: **Zero runtime dependencies. Permanently.** All seven implementations depend only on their language's standard lib

## 星数曲线

```mermaid
xychart-beta
    title "blackwell-systems/gcf 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-12-02", "2026-12-05"]
    y-axis "stars" 59 --> 65
    line [61, 60, 61, 62, 63, 64, 64]
```

2026-11-02 61 → 2026-12-05 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `834273e21f25` · [字段定义](../../DATASET.md)*
