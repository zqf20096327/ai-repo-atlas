# XiaomiMiMo/MiMo-Code

⭐ 13,803 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/XiaomiMiMo/MiMo-Code) · [官网](https://mimo.xiaomi.com/mimocode) · 组织维护 · 中文 README

**终端原生的 AI 编程助手 CLI：读写代码、管理 Git 并跨会话记忆项目**

小米 MiMo 团队发布的终端 AI 编码工具，提供 build/plan 多 agent 模式、SQLite FTS5 跨会话持久记忆、上下文自动压缩与预算注入、树形任务跟踪、子 agent 并行与 /goal 停止条件判定。内置 deep-research、fact-check、research-experiment 三个确定性 workflow 及 PDF 生成、arXiv 检索、论文写作等技能，按 BM25 相关性自动加载。支持接入任意 OpenAI 兼容 API 与主流提供商 OAuth，提供 curl 一行安装脚本；另有以 MiMo Code 为核心引擎的 Xiaomi MiMo Desktop 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 2,18 位贡献者
- 涨星:近 1 天 **+10**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 跨会话持久记忆：MEMORY.md、checkpoint、任务进度经 SQLite FTS5 检索并在会话恢复时自动注入
- build/plan 多 agent 模式与可并行、可取消的子 agent 系统
- 内置 deep-research、fact-check、research-experiment 三个确定性 workflow
- 任意 OpenAI 兼容 API 接入，支持从小米平台、Codex、Claude Code 等多种方式配置

## 适用场景

- 在终端里让 agent 读写代码、运行命令并管理 Git
- 跨会话保持对项目的深入理解，无需重复交代上下文
- 生成带引用的多来源研究报告或对事实做交叉核验
- 对可机械验证的指标运行自主优化实验循环

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: MiMoCode is a terminal-native AI coding assistant. It can read and write code, run commands, manage Git, and use a 
> L13: MiMoCode supports connecting to any mainstream LLM provider API.
> L21: Xiaomi MiMo Desktop is built for real-world work: one conversation can handle office work, design, coding, and mult

## 星数曲线

```mermaid
xychart-beta
    title "XiaomiMiMo/MiMo-Code 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13794 --> 13819
    line [13797, 13796, 13797, 13798, 13796, 13798, 13799, 13803, 13804, 13807, 13809, 13807, 13809, 13810, 13811, 13813, 13812, 13814, 13813, 13814, 13817, 13815, 13811, 13803]
```

2026-11-25 13,797 → 2026-12-24 13,803（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ba77e05d5280` · [字段定义](../../DATASET.md)*
