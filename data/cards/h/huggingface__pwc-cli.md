# huggingface/pwc-cli

⭐ 227 · Python · 推送 2026-12-11 · [GitHub](https://github.com/huggingface/pwc-cli) · 组织维护

**面向 agent 与人类的 Papers with Code 目录 CLI 与 MCP 服务器**

命令行客户端，用于探索和编辑 Papers with Code 论文目录；同时提供供编码 agent 使用的 Skill 与托管 MCP 服务器（每条研究命令对应一个工具）。支持论文搜索、SOTA 基准浏览、论文元数据与 Markdown 读取、相关/趋势论文发现、论文谱系追踪，以及任务、方法、会议、组织、框架的检索。公开读取匿名、只读、无需 API key 或 Python 环境；论文编辑需认证且限定单篇，含每日 20 篇 distinct-paper 限额。提供预编译二进制安装器（含 SHA-256 校验与来源证明）与源码安装（Python 3.10+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 MCP 服务器（Streamable HTTP），每条 pwc 研究命令对应一个工具，兼容新版与 legacy 客户端
- 预编译二进制安装器：SHA-256 校验、GitHub build-provenance 证明，支持 Linux x86-64 与 macOS 双架构
- Skill 由本地 CLI 生成并与版本匹配，可安装到 Codex/Cursor/OpenCode 等 agent 的 Skills 目录
- 机器可读输出：任意数据命令支持 --json，含 schema_version，稳定退出码 0/2/3/4

## 适用场景

- 让编码 agent 检索论文、查 SOTA 基准与排行榜评估
- 在终端按 arXiv ID 或标题查看论文元数据、代码链接与评估表
- 追踪论文的前驱与后续工作（lineage）
- 通过 agent 以带认证流程批量提交论文评估修正

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A fast command-line client for exploring and editing the
> L5: coding agents and a hosted Model Context Protocol server.
> L9: The `mcp_server` package exposes an anonymous, read-only,

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pwc-cli 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 216 --> 228
    line [217, 218, 219, 221, 222, 223, 224, 225, 226, 227, 227]
```

2026-11-17 217 → 2026-12-16 227（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f341e19828f0` · [字段定义](../../DATASET.md)*
