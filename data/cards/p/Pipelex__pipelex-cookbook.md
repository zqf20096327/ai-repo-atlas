# Pipelex/pipelex-cookbook

⭐ 39 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Pipelex/pipelex-cookbook) · [官网](https://pipelex.com) · 组织维护

**以 MTHDS 编写、通过 Pipelex 运行的 AI 方法示例集**

Pipelex 官方示例仓库，收录可直接按地址运行的方法示例：AI 系统登记表问答、工程进度基线核对、Discord 周报、DPE 备案、报销审计测试批次、合成工单、投标评审、NDA 初审、发布稿生成等，另列出方法库中 v0.2.0 的十余个方法。运行入口包括聊天机器人（MCP 地址）、编码代理插件（Claude Code/Codex）、Python/TypeScript SDK 与 HTTP API、终端 CLI（uv 安装、pipelex login）。所有方法经托管 Pipelex API 运行，按账户扣费，无独立部署流程。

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

- 9 个可按地址直接运行的业务方法示例及方法库索引
- 多种运行入口：MCP、Claude Code/Codex 插件、SDK、HTTP API、终端 CLI
- MTHDS 语言手写教程与 VS Code/Cursor 扩展（语法高亮与流程图）
- 方法应用模板：npm create @pipelex/method-app

## 适用场景

- 照着示例把文档问答、NDA 初审等方法跑起来再改造
- 用 /pipelex-integrate 在 Python/TypeScript 代码里调用方法
- 从方法生成一个可运行的 web 应用雏形
- 学习 MTHDS 语言的管道与结构化输出写法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L4:  Worked examples of AI methods, written in MTHDS and run with Pipelex, to read, run and adapt.
> L78: Each of these methods runs on the hosted Pipelex API by its address, through every door above, with nothing to inst

## 星数曲线

```mermaid
xychart-beta
    title "Pipelex/pipelex-cookbook 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-26", "2026-12-07"]
    y-axis "stars" 38 --> 41
    line [40, 39, 39]
```

2026-11-07 40 → 2026-12-07 39（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c9cc59578e24` · [字段定义](../../DATASET.md)*
