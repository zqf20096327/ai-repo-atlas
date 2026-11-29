# cyberkaida/reverse-engineering-assistant

⭐ 981 · Java · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/cyberkaida/reverse-engineering-assistant) · 个人维护

**Ghidra MCP 服务器：让 LLM 执行逆向工程分析任务**

ReVa 是一个 Ghidra 扩展，提供 MCP 服务器，使 AI 语言模型能够调用 Ghidra 的逆向工程功能。采用面向 LLM 设计的小工具集（工具驱动方法），通过 schema 容错、纠错回传、补充命名空间与交叉引用等手段降低上下文消耗与幻觉，支持大型二进制和固件镜像。提供 assistant 模式（连接运行中的 Ghidra UI 协同分析）与 headless 模式（自动化、CI/CD、Docker、PyGhidra），并附带 Claude Code 插件市场与多项逆向技能。安装方式为下载 Ghidra 扩展或 gradle 源码构建，需匹配 Ghidra 12.0+ 及对应 Java 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具驱动设计：小型工具加 schema 容错与纠错回传，降低幻觉与上下文占用
- assistant/headless 双模式，headless 支持自动化、CI/CD、Docker 与 PyGhidra
- 可与其他 MCP 服务器组合（如 GitHub、Kagi）扩展分析能力
- 附带 Claude Code 插件市场，含逆向、分诊、规划等多个技能

## 适用场景

- 逆向分析中让 AI 识别算法、重命名变量、修复数据类型
- CTF 题目分析与自动生成解题脚本
- 在 CI/CD 流水线中对二进制做自动化分析
- 对两个二进制做导入对比并解释差异

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > A Ghidra extension that provides a Model Context Protocol (MCP) server for AI-assisted reverse engineering
> L5: ReVa (Reverse Engineering Assistant) is a **Ghidra MCP server** that enables AI language models to interact with Ghi
> L9: ReVa is different from other efforts at building AI assistants for RE tasks because it uses a _tool driven approach_

## 星数曲线

```mermaid
xychart-beta
    title "cyberkaida/reverse-engineering-assistant 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 869 --> 991
    line [882, 884, 885, 886, 887, 888, 879, 952, 954, 956, 957, 958, 961, 962, 964, 966, 968, 971, 972, 974, 975, 978, 980, 981, 981]
```

2026-10-27 882 → 2026-11-29 981（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3879a0f58c3e` · [字段定义](../../DATASET.md)*
