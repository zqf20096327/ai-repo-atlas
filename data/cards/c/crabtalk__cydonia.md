# crabtalk/cydonia

⭐ 338 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/crabtalk/cydonia) · [官网](https://cydonia.sh) · 个人维护

**面向编码 agent 的本地原生知识库：条目可被 AI 引用读写**

用 Rust 基于 GPUI 与 Bezel 编写的开源知识库，内容以文章、看板、表格、画布、会话与设计稿等条目形式存放在项目目录的 `.cydonia/` 下，条目带编号供人与 agent 引用（如 `#12:5-7`）。Claude Code、Codex 及任意 ACP agent 通过 MCP 对条目进行读写；支持从 ACP 注册表安装 agent 或接入自己的 agent。提供 shell 脚本、Windows PowerShell 脚本与 cargo 源码安装途径，许可证为 MIT。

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

- 条目（文章/看板/表格/画布/会话/设计稿）存于项目目录，带可引用编号
- Claude Code、Codex 及任意 ACP agent 通过 MCP 读写条目
- 可从 ACP 注册表安装 agent 或使用自定义 agent
- 提供 macOS/Linux、Windows 安装脚本及 cargo 源码构建

## 适用场景

- 为编码 agent 维护随项目目录存放的知识文档
- 让多个 agent 通过 MCP 读写同一份项目条目
- 以看板卡片方式向 agent 分派任务

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: An open-source, native knowledge base for coding agents, written in Rust on
> L10: canvases and designs live in your project directory, where Claude Code, Codex
> L11: and any ACP agent read and write them over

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fe077d78a9b6` · [字段定义](../../DATASET.md)*
