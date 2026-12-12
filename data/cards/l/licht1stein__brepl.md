# licht1stein/brepl

⭐ 70 · Clojure · NOASSERTION · 推送 2026-11-17 · [GitHub](https://github.com/licht1stein/brepl) · 个人维护

**为 AI 编码代理修复括号并求值 Clojure REPL 的工具**

面向 AI 辅助 Clojure 开发的 REPL 工具：通过 Claude Code/ECA 的 hook 系统在文件编辑前自动校验并修复括号（基于 parmezan，纯 Clojure 实现），编辑后在运行中的 nREPL 里求值变更文件以提供即时错误反馈；同时可作为轻量 CLI nREPL 客户端，支持 -e 求值、-f 加载文件、heredoc 模式、自动端口发现与环境变量配置。通过 bbin、curl 下载、Nix 或源码安装，运行于 Babashka。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑前自动修复不匹配的括号，无法修复时返回明确语法错误
- 通过 hook 在编辑后自动在运行中的 REPL 求值文件
- 自动发现 .nrepl-port 或扫描运行中的 nREPL 服务器进程
- 提供技能文件（SKILL.md）与 heredoc 求值模式

## 适用场景

- 让 Claude Code/ECA 写 Clojure 代码时自动处理括号与 REPL 反馈
- 在终端一次性求值 Clojure 表达式或执行脚本文件
- monorepo 中多项目同时进行 REPL 交互开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **brepl** (Bracket-fixing REPL) enables AI-assisted Clojure development by solving the notorious parenthesis proble
> L16: **Primary use case:** Claude Code, ECA, and other AI coding agents that need reliable Clojure syntax handling and i

## 星数曲线

```mermaid
xychart-beta
    title "licht1stein/brepl 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-12-02", "2026-12-05", "2026-12-12"]
    y-axis "stars" 68 --> 71
    line [70, 69, 70, 69, 70, 70]
```

2026-11-13 70 → 2026-12-12 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd34d87d3097` · [字段定义](../../DATASET.md)*
