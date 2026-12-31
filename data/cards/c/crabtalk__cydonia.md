# crabtalk/cydonia

⭐ 338 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/crabtalk/cydonia) · [官网](https://cydonia.sh) · 个人维护

**编码 agent 的本地知识库：文章/看板/表格由 agent 经 MCP 读写**

用 Rust 基于 GPUI 编写的开源原生知识库，条目包括文章、看板、表格、画布、会话、设计与影片，存放在项目目录 `.cydonia/` 下。所有条目带编号（如 `#12`、`#12:5-7`），供用户与 agent 引用；Claude Code、Codex 及任何 ACP agent 通过 MCP 读写这些条目。支持从 ACP 注册表安装 agent 并在面板或终端中运行会话。提供 shell/PowerShell 安装脚本与 cargo 源码安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条目统一编号，agent 可精确引用（#12、#12:5-7）
- 支持 Claude Code、Codex 与任意 ACP agent 经 MCP 读写
- 条目类型覆盖文章、看板、表格、画布、会话、设计、影片
- 项目存储自带 .gitignore，与项目源码隔离

## 适用场景

- 为编码 agent 维护项目内的文档与知识条目
- 通过看板把卡片或列逐个交给 agent 处理
- 在桌面端统一运行与查看多个 ACP agent 会话

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: An open-source, native knowledge base for coding agents, written in Rust on
> L10: canvases, designs and films live in your project directory, where Claude Code,
> L11: Codex and any ACP agent read and write them

## 星数曲线

```mermaid
xychart-beta
    title "crabtalk/cydonia 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 319 --> 339
    line [320, 323, 324, 325, 326, 328, 327, 328, 329, 330, 334, 333, 334, 335, 336, 337, 338, 338]
```

2026-12-02 320 → 2026-12-31 338（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `265f74ad0435` · [字段定义](../../DATASET.md)*
