# phil65/acptui

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/phil65/acptui) · [官网](https://phil65.github.io/acptui/) · 个人维护

**面向 ACP v2 编码 agent 的终端 UI 客户端**

基于 Agent Client Protocol v2 草案的终端界面，用于在终端中运行和交互支持该协议的 AI 编码 agent：渲染流式 Markdown、带 diff 的工具调用、agent 持有的实时终端、权限提示、计划侧栏、表单填写、会话历史与多标签并行会话。UI 用 Textual 实现，协议层为 aclientp 的类型化 v2 客户端，实现全部客户端侧接口，并通过 initialize 协商协议版本，版本不符则报错退出。Python 3.14+，AGPL-3.0 许可，自带无需 API key 的 demo agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 ACP v2 全部客户端侧接口（schema v2.0.0-beta.8）并做版本协商
- 多标签并行会话，每标签独立 agent 进程，侧栏实时显示计划与项目树
- 终端内绘制图像与 Mermaid 图（kitty graphics/Sixel/half blocks）
- 自带无 LLM、无 API key 的 demo agent，可通过 serve 在浏览器使用

## 适用场景

- 在终端中与 Claude Code、Codex 等 ACP v2 agent 交互
- 同时运行多个 agent 会话并对比其状态
- 本地试用 ACP v2 协议功能而无需 API key（demo agent）

## 场景标签

 · 领域:开发者工具/agent 客户端

## 证据(README 行号)

> L27: **acptui** is a terminal UI for AI coding agents that speak the
> L49: The protocol layer is aclientp's typed v2
> L123: acptui implements the whole client side of ACP v2 (schema `v2.0.0-beta.8`): every

## 星数曲线

```mermaid
xychart-beta
    title "phil65/acptui 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d8d711144844` · [字段定义](../../DATASET.md)*
