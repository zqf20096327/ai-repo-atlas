# Tardo/OdooTerminal

⭐ 155 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Tardo/OdooTerminal) · 个人维护

**给 Odoo 开发者的浏览器终端扩展，命令控制 Odoo**

面向 Odoo（11–20 版本）开发者的 WebExtension，在浏览器中提供类终端界面，通过 json-rpc 执行 create/search/read/write/install 等命令，且不修改 Odoo 类。支持别名、嵌套调用、recordset 赋值、for 循环批量操作、文件发送与 websocket 连接（Odoo 16+）。还包含一个自主 agent 形式的 AI 模式，运行期间锁定 Odoo 并可中途停止。加载开销约 24ms，屏幕缓冲上限 750 行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过浏览器扩展在 Odoo 页面内提供 json-rpc 终端命令
- 支持别名、嵌套调用、recordset 与 for 循环批量操作
- 提供自主 agent 的 AI 模式，运行时可 Stop/Unlock
- 支持 Mozilla、Chrome、Edge 三个应用商店安装

## 适用场景

- 在浏览器里直接执行 Odoo 记录的增删查改
- 用 for 循环批量创建或取消 Odoo 记录
- 让 AI agent 自主完成 Odoo 操作任务

## 场景标签

 · 领域:开发工具/ERP

## 证据(README 行号)

> L16: This web extension adds a terminal-like to control Odoo (11 to 20). All implemented commands use the tools provided
> L32: The terminal also includes an **AI mode** (autonomous agent) accessible via the AI button in the terminal toolbar. 

## 星数曲线

```mermaid
xychart-beta
    title "Tardo/OdooTerminal 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 154 --> 156
    line [155, 155]
```

2026-12-01 155 → 2026-12-31 155（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f4ca899eb22f` · [字段定义](../../DATASET.md)*
