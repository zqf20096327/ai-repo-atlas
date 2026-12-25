# THU-WingTecher/swelsp

⭐ 22 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/THU-WingTecher/swelsp) · 组织维护 · 中文 README

**为编码 Agent 提供 LSP 语义代码导航工具的安装器**

SWELSP 通过一条安装命令为 Claude Code 等编码 Agent 接入三个基于语言服务器（LSP）的导航工具：get_code_overview、read_def、find_refs，从语言服务器直接获取符号、定义与调用者。安装器创建隔离 venv、注册 MCP 服务器、在 CLAUDE.md 写入使用说明并添加非阻断的上下文提示 hooks。支持 Claude Code（主要目标，Python/Go/JS-TS 已测试）、Codex CLI、OpenHands 与 mini-swe-agent。Java 因 JDTLS 问题不支持。提供配对实验的测量结果，作者注明样本小且为有利场景。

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

- 三个语义导航工具：get_code_overview、read_def、find_refs，来自语言服务器
- 一条命令安装：隔离 venv、MCP 服务器注册、CLAUDE.md 合并写入，保留已有配置并备份
- hooks 采用一次性提示、不阻断原生工具的轻量引导方式
- 兼容 Claude Code、Codex CLI、OpenHands、mini-swe-agent 四类 Agent 平台

## 适用场景

- 让 Claude Code 用符号定义/引用查找代码，替代多轮 grep
- 在 SWE-bench 类 agent 实验中加入符号感知导航工具
- 在不改项目 Pyright 配置的情况下把 tests/ 纳入索引范围

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **SWELSP closes that gap.** One installer command gives Claude Code three LSP-powered navigation tools, tells it ho
> L127: 1. **LSP backend** — tool calls are routed through our Serena fork to your project's language servers.

## 星数曲线

```mermaid
xychart-beta
    title "THU-WingTecher/swelsp 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 23
    line [3, 19, 20, 21, 22]
```

2026-12-20 3 → 2026-12-25 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ccff534cf0ea` · [字段定义](../../DATASET.md)*
