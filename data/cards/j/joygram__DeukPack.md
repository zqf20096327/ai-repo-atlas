# joygram/DeukPack

⭐ 20 · Handlebars · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/joygram/DeukPack) · [官网](https://deuklab.com/deukpack) · 组织维护

**为 AI 代码生成提供单一 schema 数据契约的多语言序列化生成器**

一个 schema 先行的代码生成工具：输入 .deuk/.proto/.thrift，一键生成 TypeScript、JavaScript、Python、C#、C++、Rust、Go 七种语言的类型与序列化器，运行时随生成代码内置，零额外依赖。面向在多语言、多服务边界维护数据一致性的开发者，特别是让 agent 编写代码的团队：agent 只编辑 schema 并运行生成命令，字段错误转为编译期错误。兼容 protobuf/Thrift 字节，提供六种线格式，npm 安装后附带可供 Claude Code、Codex、Gemini CLI 调用的 agent skill。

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

- 单一 schema 生成 7 种语言的类型与序列化器，输出为普通源码，删除工具后项目仍可构建
- 六种线格式（dppack/xpb/xtbinary/xtcompact/dpjson/dpcsv），与 protobuf、Thrift 字节双向兼容
- npm 安装即注册 agent skill，供 Claude Code、Codex、Gemini CLI 使用
- 7 语言 × 6 格式跨语言字节互读校验（42 个方向）

## 适用场景

- 游戏服务器（Unity C#）与 Web 前端（TS）之间的网络包定义
- 多语言微服务间消息与 DTO 的统一 schema 管理
- 让 AI agent 基于生成的类型编写业务逻辑而非猜测字段
- 存档、缓存、日志等以字节保存的数据序列化

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L22: - **DeukPack gives the agent a contract, not a guess.** The schema file is the answer key
> L26: - `npm i deukpack` registers the DeukPack skill. Claude Code, Codex and Gemini CLI know how to use it
> L178: - Output languages: C# · Python · JavaScript · TypeScript · C++

## 星数曲线

```mermaid
xychart-beta
    title "joygram/DeukPack 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-29 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b18744d24f0f` · [字段定义](../../DATASET.md)*
