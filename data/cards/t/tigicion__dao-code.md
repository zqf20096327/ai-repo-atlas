# tigicion/dao-code

⭐ 606 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tigicion/dao-code) · [官网](https://www.npmjs.com/package/dao-code) · 个人维护 · 中文 README

**面向 DeepSeek 的开源终端编码 agent，主打低 token 成本**

命令名为 dao 的终端 AI 编码助手：读取代码、写代码、运行命令、修 bug，流式输出推理与工具调用，写/执行操作经审批门控。目标模型为 DeepSeek V4（1M 上下文），通过字节稳定的系统前缀提升缓存命中率以控制成本。支持跨会话 Markdown 记忆、自动压缩、会话恢复、子代理、MCP/Skills/Hooks 扩展。提供 shell 安装脚本、Releases 二进制、npm 与源码四种安装方式，需 DeepSeek API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字节稳定前缀配合 DeepSeek 前缀缓存，附 /cost 命中率与花费统计
- 跨会话记忆以可编辑的 Markdown 文件存储于 ~/.dao/projects/<repo>/memory/
- 24 个工具、审批门控、secret 扫描/SSRF/沙箱等防御机制，兼容 Claude Code 技能格式与 MCP
- 自动压缩承载长任务，todo 列表在压缩后保留，支持 --goal 自主模式

## 适用场景

- 在终端里让 agent 读写代码并修复 bug，逐步审批敏感操作
- 长时间自主跑大型编码任务并保留会话恢复与任务清单
- 控制 API 调用成本，复用前缀缓存跑 SWE 类修复任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Dao Code (command `dao`) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and f
> L78: > **Basics (mirror CC, all shipped):** 24 tools · boundary-based permissions (workspace allowed + catastrophic-comm
> L166: You ──▶ Ink TUI ──▶ agent loop ──▶ DeepSeek V4

## 星数曲线

```mermaid
xychart-beta
    title "tigicion/dao-code 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 588 --> 808
    line [788, 789, 790, 654, 653, 608, 607, 606, 606]
```

2026-12-04 788 → 2027-01-02 606（-182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bb366da1508f` · [字段定义](../../DATASET.md)*
