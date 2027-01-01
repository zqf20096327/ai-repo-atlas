# THU-WingTecher/swelsp

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/THU-WingTecher/swelsp) · 组织维护

**给 Claude Code 等编码 agent 提供 LSP 语义代码导航工具**

通过一条安装命令为编码 agent（Claude Code 为主要目标）接入基于语言服务器（Serena fork）的三个语义导航工具：get_code_overview、read_def、find_refs，用于符号概览、定义定位与引用查找；安装脚本创建隔离 venv、注册 MCP 服务器、写入 CLAUDE.md 管理块并添加不阻塞原生工具的提示钩子。支持 Python/Go/JS-TS 已验证，C/C++/Ruby/Rust/PHP 在测试中，Java 因 JDTLS 问题不支持。MIT 许可，需 Python 3.12+ 与 Linux。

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

- 三个 LSP 工具：符号概览、定义读取、引用/调用者查找
- 一条命令安装：隔离 venv、MCP 注册、CLAUDE.md 管理块、备份原配置
- 提示式钩子建议使用，不阻塞 grep/Read/Bash 等原生工具
- 支持 Claude Code、Codex CLI、OpenHands、mini-swe-agent 四类平台

## 适用场景

- 让编码 agent 用语义方式查找定义与调用者，减少 grep 轮次
- 在严格 Pyright 配置下仍索引 tests 等目录
- 在自有 agent 实验中复用 LSP 后端做符号感知探索

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **SWELSP closes that gap.** One installer command gives Claude Code three LSP-powered navigation tools, tells it ho
> L20: ## 🧩 Compatibility
> L137: *Exposed in Claude Code as `mcp__swelsp__…`. Other MCP clients can launch the server with `swelsp mcp`; `swelsp ca

## 星数曲线

```mermaid
xychart-beta
    title "THU-WingTecher/swelsp 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 1 --> 26
    line [3, 19, 20, 21, 22, 23, 24, 24]
```

2026-12-20 3 → 2027-01-01 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c9dc7ad9a414` · [字段定义](../../DATASET.md)*
