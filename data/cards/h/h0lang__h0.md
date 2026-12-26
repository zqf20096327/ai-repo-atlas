# h0lang/h0

⭐ 8 · PowerShell · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/h0lang/h0) · [官网](https://h0lang.com) · 组织维护

**为 AI agent 设计的自举原生编程语言与工具链**

H0 是一门定位为 AI agent 而非人类使用的原生编程语言：使用位置寄存器、每行一节的 Tape 语法，并以 Unicode 谚文音节块（U+AC00–U+D7A3）作为指令与宏编码空间。其自举原生编译器不依赖 LLVM、GCC、Rust、Node.js 或 Python，直接生成 Windows x64 PE、Linux x64 ELF 与 RV64 裸机机器码。提供 Codex CLI、Claude Code、Copilot、Gemini CLI 等客户端的 skill/plugin 安装方式，以及 Scoop、Homebrew、预编译压缩包分发，可编译独立 MCP server 二进制并支持 Merkle-Tape 分段校验与乐观并发补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自举编译器零外部工具链，直接输出 PE/ELF/RV64 机器码
- 可编译 45.7 KB 静态 ELF 的 stdio MCP server（JSON-RPC 2.0，4 个工具）
- 为 Codex CLI、Claude Code、Copilot、Gemini CLI 提供 skill/plugin 安装
- Merkle-Tape 分段哈希与 Proof-Patch 乐观并发补丁机制

## 适用场景

- 为 Claude Desktop、Cursor 等 MCP 客户端编译零依赖本地工具 server
- 多个 agent 并行修改同一 H0 代码库时检测过期补丁冲突
- 生成可自校验源码哈希的自携带（self-carrying）可执行文件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **The zero-dependency native programming language built for AI agents — not humans.**
> L132: H0 uses positional registers, flat 1-line-per-section Tape, and **Unicode's 11,172-syllable Hangul block** (`U+AC0
> L184: 1. **Zero-Dependency Native MCP Servers & Agent Micro-Tools**

## 星数曲线

```mermaid
xychart-beta
    title "h0lang/h0 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 8, 8]
```

2026-12-20 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b21ced480921` · [字段定义](../../DATASET.md)*
