# Apertur3/headroom

⭐ 18 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Apertur3/headroom) · [官网](https://github.com/Apertur3/headroom#readme) · 个人维护

**为 AI 编码代理读取订阅限额的守护进程：回答 go/wait/reroute**

headroomd 守护进程读取 Claude、Codex、Kimi 订阅服务的 5 小时/周/月限额（Antigravity 与 Grok 为实验性），并探测本地 vLLM 或 llama.cpp 服务是否空闲，通过 CLI 或 MCP 向编码代理返回 go、wait 或 reroute 决策；读取失败或过期时输出 UNKNOWN 而非数字。支持容量预约、租约、路由回退与历史记录，无遥测、零运行时依赖。面向让多个代理分发任务的开发者，提供 npm/Homebrew 安装与 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 5 个订阅服务限额与 2 类本地服务器（vLLM/llama.cpp）状态
- 通过 CLI 与 MCP 提供 can/gate/route 决策与容量预约
- Claude Code 插件与 hook：每次 prompt 附带一行配额信息
- 读取失败/过期输出 UNKNOWN，无遥测、零运行时依赖

## 适用场景

- 多个编码代理并行分发任务前检查账户余量
- 配额不足时自动路由到回退账户或本地服务器
- 在终端查看各账户用量百分比、重置时间与节奏状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: headroomd reads the 5-hour, weekly and monthly limits that Claude, Codex and Kimi report (Antigravity and Grok are e
> L180: One daemon reads quota across Claude, Codex, Antigravity, Grok, Kimi, and local vLLM or llama.cpp

## 星数曲线

```mermaid
xychart-beta
    title "Apertur3/headroom 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-12-04 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e6ac0c171a6` · [字段定义](../../DATASET.md)*
