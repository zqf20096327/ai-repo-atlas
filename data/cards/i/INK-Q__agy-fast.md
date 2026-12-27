# INK-Q/agy-fast

⭐ 6,368 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护 · 中文 README

**给 Google Antigravity 编码 agent 提速降额的本地 MCP 插件**

面向 Google Antigravity（CLI/Desktop 2.0/IDE）的非侵入式本地 MCP 插件：将高频搜索、多语言符号大纲、原子多文件编辑、构建/测试检查合并为批量本地调用，并在会话启动时注入一次工作区快照，从而减少 LLM 轮次、计费 token 配额与上传流量，不修改客户端二进制、不绕过内置安全评估。零运行时依赖，需 Node.js ≥20；也可作为纯 MCP stdio 服务器挂到任意标准 MCP 主机。基于 55 个真实会话（8,446 轮、17,302 次工具调用）的瓶颈分析设计，附带离线基准 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Stdio MCP 服务器提供 5 个组合式批量工具（批量搜索/多文件编辑/检查等）
- SessionStart 钩子以约 35–50ms 注入 ≤1.5KB 工作区快照
- 支持任意标准 MCP 主机通过 npx 挂载纯 MCP 服务器
- 附离线 transcript.jsonl 基准分析与 A/B 对比 CLI

## 适用场景

- Antigravity 长任务中减少交互轮次与 token 消耗
- 团队按仓库共享安装统一的 agent 提速插件
- 在第三方 MCP 主机中复用其批量搜索/编辑工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Latency, Token-Quota & Tool-Call Accelerator Plugin for Google Antigravity**
> L23: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L86: #### Standalone Pure MCP Server (Any Standard MCP Host)

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1526 --> 6808
    line [1966, 2400, 2694, 2952, 3246, 3571, 3987, 4179, 4346, 4669, 5137, 5325, 5463, 5528, 5585, 5704, 5768, 5876, 5947, 5992, 6032, 6125, 6182, 6241, 6297, 6343, 6368]
```

2026-11-28 1,966 → 2026-12-27 6,368（+4,402）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `25d83a4e1851` · [字段定义](../../DATASET.md)*
