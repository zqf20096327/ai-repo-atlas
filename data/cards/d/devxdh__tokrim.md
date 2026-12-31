# devxdh/tokrim

⭐ 139 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**修剪 AI 编码代理读取的终端输出，节省 token 与成本**

本地运行的 Rust CLI（tkr），位于常用命令与 AI 编码代理之间：对 cargo、git、gh、curl、pytest 等 49 个工具的输出进行压缩，保留错误、行号、代码、diff 与合法 JSON；被缩短的输出写入本地 .raw 备份文件供代理回读。通过 tkr init 为 12 种代理写入规则与 hook，或经内置 MCP 服务器接入无 hook 的客户端。附 tkr audit 预估节省、tkr stats 统计与基准报告。限制：以读文件为主的会话节省幅度接近基线方差。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 49 个常用工具的输出修剪，保留错误与合法 JSON
- tkr init --hook 为 Antigravity、Claude Code、Cursor 等配置 hook
- 缩短输出写 0600 .raw 本地备份，24 小时后删除
- tkr audit 与 tkr stats 提供按项目/本机的节省统计

## 适用场景

- 让编码代理在跑测试和 git 操作时少消耗 token
- 接入无 shell hook 的 MCP 客户端（Claude Desktop、Zed）
- 在改造代理配置前用 audit 预估项目可节省的输出量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A small local tool that trims long terminal output before your agent reads it — meaningful cuts on shell-heavy work
> L22: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 152
    line [7, 14, 18, 24, 37, 51, 57, 73, 91, 106, 109, 118, 137, 139]
```

2026-12-16 7 → 2026-12-31 139（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cfc4b885ad05` · [字段定义](../../DATASET.md)*
