# joygram/DeukPack

⭐ 20 · Handlebars · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/joygram/DeukPack) · [官网](https://deuklab.com/deukpack) · 组织维护 · 中文 README

**给开发者：一种 IDL 生成 6 种语言的类型对象与序列化代码**

由 deuklab 开发的代码生成器：读取 .deuk、.proto 或 .thrift 单一 IDL，生成 C#、Python、TypeScript、JavaScript、C++、Rust 的类型对象与序列化器，输出原生 dppack、protobuf 兼容 xpb、Thrift 兼容及 JSON/CSV 共 6 种格式，覆盖字节、流与文件 I/O。以 npm 全局 CLI 分发，需 Node.js 18+；生成代码自带运行时无需额外安装包。附带 Agent Skills 注册机制：安装时向 ~/.claude/skills 写入技能文件，使 Claude Code 等读取 Agent Skills 的 agent 具备编写 IDL 与调用编解码器的能力。Windows x64 与 Linux x64 已观测，Clang/macOS 未观测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 IDL（.deuk/.proto/.thrift）生成 6 种语言的对象与序列化器
- 6 种序列化格式均通过与 Apache Thrift、protobufjs 等官方实现的双向交叉验证（30 方向 × 6 格式）
- npm 安装时自动注册 Claude Code Agent Skill（DEUKPACK_NO_SKILL=1 可跳过）
- 生成的代码自带运行时，Python 对象基于 pydantic v2

## 适用场景

- 跨语言项目中统一从一份 IDL 生成各端数据对象与二进制序列化代码
- 已有 proto/thrift schema 需要生成多语言编解码器时
- 让 Claude Code 等 agent 按技能规范编写 IDL 并生成、调用编解码器

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A code generator that turns one IDL into typed objects and serializers.
> L109: - `npm i -g deukpack` registers the DeukPack skill at `~/.claude/skills/deukpack/`
> L132: - Needs Node.js 18 or later

## 星数曲线

```mermaid
xychart-beta
    title "joygram/DeukPack 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-11"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-29 19 → 2026-12-11 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a6e99cc17d51` · [字段定义](../../DATASET.md)*
