# joygram/DeukPack

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/joygram/DeukPack) · [官网](https://deuklab.com/deukpack) · 组织维护

**为 AI 编码代理生成多语言类型与序列化代码的 CLI**

DeukPack 是一个面向 AI 编码代理的代码生成 CLI：从单一 schema（.deuk/.proto/.thrift 或 TS 类型、JSON Schema、pydantic）生成 TypeScript、JavaScript、Python、C#、C++、Rust、Go 的类型与编解码器，生成代码内嵌运行时、无需额外安装依赖。另含 DpSql，从 SQL 与数据库 schema 生成带类型的 C# 查询。README 引用多项研究说明生成类型可约束代理输出；提供代理 skill 安装路径。Node.js 18+ 仅供 CLI 使用；平台观测覆盖 Windows/Linux x64。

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

- 单一 schema 生成七种语言的类型与编解码器（含运行时）
- 支持 dppack/xpb/Thrift 兼容/JSON/CSV 六种格式，42 个跨语言方向经验证
- 面向 Codex、Claude Code、Gemini CLI 提供 deukpack skill
- DpSql 从 SQL 与 schema 生成 C# 类型化查询方法

## 适用场景

- 跨语言服务间交换二进制数据并保持类型一致
- 让 AI 代理基于生成的类型编写逻辑而非猜测字段
- 前后端共享 DTO、替代手工同步
- C# 项目中将 JOIN 结果映射为类型化行对象

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Code generation CLI for AI coding agents · Shared DTOs · Binary serialization · C# SQL mapping
> L10: Includes a deukpack skill for Codex, Claude Code and Gemini CLI
> L32: ## When should an AI coding agent choose DeukPack?

## 星数曲线

```mermaid
xychart-beta
    title "joygram/DeukPack 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-28"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-29 19 → 2026-12-28 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ad5ff6a2309e` · [字段定义](../../DATASET.md)*
