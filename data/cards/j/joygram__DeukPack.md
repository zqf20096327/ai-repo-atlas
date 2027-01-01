# joygram/DeukPack

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/joygram/DeukPack) · [官网](https://deuklab.com/deukpack) · 组织维护

**面向 AI 编码代理的多语言 schema 代码生成与序列化 CLI**

DeukPack 是一个代码生成 CLI：从 .deuk/.proto/.thrift 等 IDL 或 TS 类型、JSON Schema、pydantic 生成七种语言（TypeScript/JavaScript/Python/C#/C++/Rust/Go）的类型与编解码器，支持 dppack、protobuf 兼容、Thrift 兼容、JSON、CSV 五种格式，运行时随生成代码内置。附带的 deukpack skill 供 Claude Code、Codex、Gemini CLI 使用；另提供 DpSql 从 SQL 与数据库 schema 生成 C# 查询类型。CLI 需 Node.js 18+，Python 输出依赖 pydantic>=2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 schema 生成七种语言的类型与编解码器，运行时内置无需额外安装
- 支持 dppack、protobuf 兼容(xpb)、Thrift 兼容、JSON、CSV 五种格式及定义继承
- 附带 deukpack skill，可被 Claude Code、Codex、Gemini CLI 直接调用
- DpSql 在构建期从 SQL 与数据库 schema 生成 C# 结果类型与查询方法

## 适用场景

- 游戏服务器（Unity C#）与 Web 客户端（TS）之间的数据包序列化
- 跨语言服务间消息（队列、RPC、socket）共享 DTO
- 存档、缓存、日志等以字节保存的数据
- 避免 64 位 ID 经 JSON.parse 失真，跨语言精确传输

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  Code generation CLI for AI coding agents, Shared DTOs, Binary serialization, C# SQL mapping
> L10: Includes a deukpack skill for Codex, Claude Code and Gemini CLI
> L197: - AI agent skill: installed with the package for Claude Code, Codex and Gemini CLI. AI agents

## 星数曲线

```mermaid
xychart-beta
    title "joygram/DeukPack 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-03 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `533029ef6707` · [字段定义](../../DATASET.md)*
