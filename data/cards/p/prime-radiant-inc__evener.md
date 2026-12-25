# prime-radiant-inc/evener

⭐ 252 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/prime-radiant-inc/evener) · 组织维护

**终端与多端的编码 agent：读改代码、跑命令直至完成**

以 Go 编写的编码 agent，在用户项目中循环执行读文件、写代码、运行命令与搜索代码，直到任务完成；通过原生 tool-calling 接入 OpenAI、Anthropic、Google 模型。提供 hub 服务连接 CLI、浏览器 workspace 与 iPhone 客户端，并支持外部 ACP harness、定时任务、Git worktree 并行隔离、MCP 服务器与插件/技能扩展。安装脚本一键部署，源码构建需另行查阅开发文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读文件、写代码、运行命令、搜索代码的循环式编码 agent
- 原生 tool-calling 接入 OpenAI、Anthropic、Google 模型
- hub 服务统一连接浏览器、CLI 与 iPhone 客户端及定时任务
- 支持 Git worktree 隔离、MCP 服务器、插件与技能扩展

## 适用场景

- 给一个 prompt 让 agent 自主完成修复或重构任务
- 在浏览器或手机上跟随并调整本地/远程主机的 agent 工作
- 用脚本和 cron 定时批量运行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Evener is a coding agent that works in your project: it reads files, runs commands, edits code, and checks the resul
> L8: curl -fsSL https://evener.org/install.sh | sh

## 星数曲线

```mermaid
xychart-beta
    title "prime-radiant-inc/evener 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 205 --> 256
    line [209, 211, 215, 217, 221, 224, 232, 234, 235, 239, 242, 246, 248, 249, 251, 252]
```

2026-11-26 209 → 2026-12-25 252（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a571d48579fc` · [字段定义](../../DATASET.md)*
