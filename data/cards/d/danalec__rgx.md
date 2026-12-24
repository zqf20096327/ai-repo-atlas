# danalec/rgx

⭐ 35 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/danalec/rgx) · 个人维护

**读取 167 种文件内部文本的 ripgrep 兼容搜索 CLI**

一个 ripgrep 兼容的命令行全文搜索工具，可在进程内直接解码 PDF、Office 文档、压缩包、磁盘镜像、数据库、邮件、媒体元数据以及 GGUF/ONNX 等模型文件，共 167 种格式，输出与 rg 相同的 path:line:text 格式与退出码，无外部依赖、无辅助子进程。针对 AI agent 场景提供 --chunk/--max-tokens 按相关度截断片段、--outline 目录提取、--mcp MCP 服务器接入、秘密文件拦截与工作区限制。提供 Windows/macOS/Linux/FreeBSD/多架构安装包，支持缓存加速重复搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内解码 167 种二进制与结构化格式，零外部依赖
- 兼容 ripgrep 的 flags、输出格式与退出码，可直接替换
- 面向 LLM 的 --chunk/--max-tokens 片段截取与 --outline 目录提取
- 内置 MCP 服务器（--mcp/--mcp-config）供 AI agent 调用

## 适用场景

- 在命令行直接搜索 PDF、Office、压缩包内部的文本
- 让编码类 agent 一次工具调用读取二进制文件内容
- 为 LLM 按相关度截取符合 token 预算的文档片段
- 在邮件归档和媒体元数据中做全文检索

## 场景标签

 · 领域:开发者工具/全文搜索

## 证据(README 行号)

> L35: ## Built for AI agents & LLMs
> L37: Coding agents (Claude Code, Cursor, Codex, Antigravity, DeepSeek Harness) rely on `ripgrep` for fast codebase searc
> L9: - **Rich metadata filtering & AI-ready** — query file attributes with `--filter`, inspect structure with `--outline`

## 星数曲线

```mermaid
xychart-beta
    title "danalec/rgx 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-25 28 → 2026-12-24 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `86130a39aadf` · [字段定义](../../DATASET.md)*
