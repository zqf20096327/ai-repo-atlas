# Juanmidev1/repo-pack

⭐ 3 · Rust · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Juanmidev1/repo-pack) · 个人维护

**给开发者把仓库打包成 LLM 上下文的 Rust CLI**

用 Rust 编写的命令行工具，将仓库内容打包为单个适配 LLM 上下文窗口的文本块。默认离线运行（仅克隆 URL 需联网），输出 XML 或 Markdown 格式，并估算 token 数。关键机制包括：tree-sitter 解析函数体做骨架压缩（--skeleton/--focus）、基于模式的密钥脱敏、基于 git diff 的变更文件打包与依赖影响分析、review/arch/bug 三种工作流预设，以及通过 stdio 运行 JSON-RPC 2.0 的 MCP 服务器模式。提供 cargo 安装与预编译二进制；脱敏为模式匹配而非完整扫描器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 骨架模式压缩函数体，保留签名与类型
- 默认替换 API key、私钥等密钥为 [REDACTED:<kind>]
- --diff/--impact 基于 git 变更及导入关系打包
- 内置 MCP server，提供 repo_map/read_files/pack_impact 三个工具

## 适用场景

- 为 LLM 准备整个仓库或指定范围的代码上下文
- 做代码评审前生成变更文件及受影响文件的打包
- 通过 MCP 让 Claude Code 等客户端调用仓库打包工具
- 在 token 预算内生成骨架压缩后的代码包

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Rust CLI that packs a repository into a single text block designed for an LLM context window.
> L7: Offline (except when cloning a URL), fast (a few milliseconds on a typical repo) and shipped as a single binary. It 
> L81: `repo-pack --mcp [PATH]` serves JSON-RPC 2.0 over stdio. `PATH` is the default repository for every tool. Tools:

## 星数曲线

```mermaid
xychart-beta
    title "Juanmidev1/repo-pack 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dcdb33c4af03` · [字段定义](../../DATASET.md)*
