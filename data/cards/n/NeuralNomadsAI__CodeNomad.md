# NeuralNomadsAI/CodeNomad

⭐ 2,684 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**面向 OpenCode 开发者的桌面/移动 AI 编码工作台**

为 OpenCode V2 提供的原生桌面、WebAssembly 浏览器与 Android 工作区：多项目窗口与标签、嵌套会话与全历史时间线导航、Git worktree 管理、Missions 长任务编排、MCP 连接与面板扩展、语音输入与对话、远程访问（密码认证、HTTPS 配对、OpenTunnel 中继）。桌面包内置 Rust 后端 `codenomad-rs` 与 OpenCode 插件，运行时无需 Node.js，但需外部提供 OpenCode V2（≥2.4.2）与 Git；无 Git 时退化为目录模式。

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

- 原生桌面、WebAssembly 浏览器与 Android 三端工作区，连接 OpenCode 共享后台服务
- Missions：带依赖关系的一次性/定时/事件驱动长任务编排
- 嵌套会话、fork、时间线全历史导航与 Git worktree 管理
- 语音输入与朗读、SideCar 内嵌可信 Web 工具、沙箱化面板扩展

## 适用场景

- 在桌面/手机上管理多个项目的 AI 编码会话
- 用 Git worktree 隔离并委托长时间运行的任务
- 通过 OpenTunnel 远程配对，从移动设备接入开发机上的会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeNomad is a **native desktop, WebAssembly browser, and Android workspace for OpenCode V2** — built for developers
> L77: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.4.3** recommended). Newer or custom version labels undergo a

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 2655 --> 2686
    line [2657, 2663, 2667, 2669, 2670, 2672, 2677, 2676, 2675, 2676, 2678, 2680, 2682, 2683, 2682, 2684, 2683, 2684]
```

2026-11-02 2,657 → 2026-12-07 2,684（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `63fddc2d08cf` · [字段定义](../../DATASET.md)*
