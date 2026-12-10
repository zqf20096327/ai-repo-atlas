# INK-Q/agy-fast

⭐ 5,137 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/INK-Q/agy-fast) · 个人维护 · 中文 README

**为 Google Antigravity 减少调用轮次与 token 消耗的本地 MCP 插件**

面向 Google Antigravity（CLI/Desktop 2.0/IDE）的零依赖本地 MCP 插件，通过将高频搜索、多文件编辑、构建/测试检查合并为批量本地调用，并注入会话启动工作区快照，降低轮次、计费 token 配额与上传流量；不修改客户端二进制、不绕过内置安全评估。需 Node.js >= 20，可选 ripgrep 加速搜索，提供 curl/npm/git clone 等多种安装方式。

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

- 批量本地 MCP 工具合并搜索、编辑与检查，平均每次调用 4.89 个逻辑操作
- SessionStart 钩子注入 ≤1.5KB 工作区快照（~35–50ms）
- 零运行时依赖，需 Node.js >= 20，可选 ripgrep 加速
- 可作纯 MCP stdio 服务器挂载到任意标准 MCP 宿主

## 适用场景

- 降低 Antigravity 编码会话的 LLM 轮次与配额消耗
- 减少多文件编辑工作流中的等待时间
- 在第三方 MCP 宿主中复用同一套批量工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **`agy-fast`** is a zero-dependency, policy-compliant local MCP plugin for **Google Antigravity** (CLI `agy`, Deskt
> L86: #### Standalone Pure MCP Server (Any Standard MCP Host)

## 星数曲线

```mermaid
xychart-beta
    title "INK-Q/agy-fast 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 27 --> 5601
    line [491, 791, 1504, 1705, 1966, 2400, 2694, 2952, 3246, 3571, 3987, 4179, 4346, 4669, 5137]
```

2026-11-23 491 → 2026-12-10 5,137（+4,646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0907ec742022` · [字段定义](../../DATASET.md)*
