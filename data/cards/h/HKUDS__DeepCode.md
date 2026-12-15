# HKUDS/DeepCode

⭐ 16,923 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**开源编码 Agent：多客户端共享本地服务，执行并验证软件工程任务**

DeepCode 是面向真实软件工程的开源编码 Agent，提供 TUI、Desktop、Web 与 Headless 四种客户端，全部连接同一本地后台服务并共享项目、会话、模型与权限。核心机制包括：Goal 完成前运行用户确认的检查清单并可选独立审查者出证、压缩保留原始措辞、Goal 卡住或超限时自动停止、会话与审批跨重启保留。通过 Ask/Read only/Full access 权限与 OS 沙箱控制 Agent 行为，每次编辑以 diff 呈现。模型须支持工具调用，DeepCode 的 self-evolution 功能尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Goal 完成验证：运行检查清单并由独立审查者逐条出证
- 四种客户端共享一个本地后台服务，会话跨客户端续接
- 支持 14 个内置 provider 模板与自定义 OpenAI/Anthropic 兼容端点
- MCP 客户端与服务端（deepcode mcp serve），八种内置 Skills 与插件机制

## 适用场景

- 让 Agent 在真实仓库中完成跨多步骤的修改并验证结果
- 在终端、浏览器与桌面端之间续接同一个编码任务
- 将论文或技术文档转化为代码库（Paper2Code）
- 以定时自动化任务运行保存的指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L68: DeepCode is an open-source Coding Agent for real software engineering. Give it
> L79: |**Deep Execution**|Search, edit, run commands, and execute tests instead of stopping at suggestions—and show the w
> L115: - **Any model.** Use any of 14 built-in providers, your own OpenAI- or

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 24 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 16842 --> 16930
    line [16849, 16851, 16853, 16857, 16859, 16860, 16859, 16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16923]
```

2026-11-16 16,849 → 2026-12-15 16,923（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0bc46fd0b7cc` · [字段定义](../../DATASET.md)*
