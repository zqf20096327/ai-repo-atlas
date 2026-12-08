# crabtalk/cydonia

⭐ 328 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/crabtalk/cydonia) · [官网](https://cydonia.sh) · 个人维护

**给编码 agent 用的本地原生知识库，存储与 MCP 读写条目**

用 Rust 基于 GPUI 与 Bezel 编写的开源知识库，面向编码 agent。条目（文章、看板、表格、画布、会话、设计稿）存放在项目目录 .cydonia/ 下，带编号引用机制（#12、#12:5-7），Claude Code、Codex 及任意 ACP agent 通过 MCP 读取和写入这些条目。支持安装 ACP registry 中的 agent 或自定义 agent，数据 local-first，MIT 许可。macOS/Linux 用 curl 脚本安装，Windows 有 PowerShell 脚本，也可 cargo install 从源码构建。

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

- 条目统一编号，agent 可引用 #12 或 #12:5-7 行范围
- 六类条目：文章/看板/表格/画布/会话/设计稿，落盘于项目目录
- 任意 ACP agent 经 MCP 读写，支持从 ACP registry 安装 agent

## 适用场景

- 让 Claude Code/Codex 等 agent 读写项目内结构化知识文档
- 团队以看板、表格形式把任务交给 agent 分批处理
- 在本地保存与项目同源的设计稿和画布供 agent 引用

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: An open-source, native knowledge base for coding agents, written in Rust on
> L10: canvases and designs live in your project directory, where Claude Code, Codex
> L11: and any ACP agent read and write them over

## 星数曲线

```mermaid
xychart-beta
    title "crabtalk/cydonia 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 133 --> 345
    line [150, 151, 162, 197, 199, 201, 207, 208, 207, 208, 210, 211, 237, 309, 320, 323, 324, 325, 326, 328, 328]
```

2026-11-08 150 → 2026-12-08 328（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fe0648054572` · [字段定义](../../DATASET.md)*
