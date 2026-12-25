# cortexkit/aft

⭐ 357 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**为 OpenCode/Pi 编码代理提供 IDE 级代码工具的插件**

AFT 以 Rust 二进制加 npm 插件适配器形式，托管 OpenCode、Pi、OMP 等编码代理的内置工具槽：把 read/edit/bash/grep 替换为基于 tree-sitter 解析、索引搜索与符号感知操作的版本，并追加 aft_ 工具族。分为感知（outline、语义检索、调用图、代码健康检查）、行动（符号级编辑、AST 搜索替换、多文件事务）、脑干（后台任务、输出压缩、PTY 会话、撤销栈）三层。支持 TypeScript、Python、Rust 等 20 余种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符号级编辑与 AST 结构化搜索替换，变更经解析、格式化并备份
- 混合语义+词法代码检索，支持本地、OpenAI 兼容或 Ollama 嵌入后端
- 后台任务、PTY 会话与多级输出压缩
- LSP 错误、死代码、重复代码等一键健康检查

## 适用场景

- 为 OpenCode 或 Pi 代理替换默认工具以减少整文件读取的 token 消耗
- 让代理按符号名编辑与跨工作区重构代码
- 在代理会话中运行长时间任务并通过 PTY 驱动 REPL

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in
> L47: |**OpenCode**|Native adapter|`@cortexkit/aft-opencode`|`disabled_tools`, `indexes`, `edit_mode`|

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 347 --> 358
    line [348, 349, 350, 349, 350, 353, 354, 355, 356, 355, 356, 357, 357]
```

2026-11-26 348 → 2026-12-25 357（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e5d4971e3d7` · [字段定义](../../DATASET.md)*
