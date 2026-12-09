# NeuralNomadsAI/CodeNomad

⭐ 2,685 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**为 OpenCode 用户提供跨桌面/浏览器/Android 的编码工作台**

面向使用 OpenCode V2 编码代理的开发者，提供原生桌面（Windows/macOS/Linux）、WebAssembly 浏览器和 Android 客户端，连接 OpenCode 共享后台服务。功能包括多项目窗口、嵌套会话与时间线导航、Git worktree 管理、Missions 任务编排、MCP 连接管理、SideCar 面板扩展、语音输入、远程访问与手机配对。运行需 OpenCode V2 2.4.2+；无 Git 时以仅目录模式运行。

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

- 原生桌面、WebAssembly 浏览器与 Android 三端接入同一 OpenCode 后台服务
- Missions 依赖感知任务编排（一次性/定时/事件驱动）
- Git worktree 创建与切换、变更审阅内嵌于工作台
- Remote Control 经 OpenTunnel 中继配对，无需开放入站端口

## 适用场景

- 在多个项目与长会话间切换管理 OpenCode 编码会话
- 用手机或浏览器远程接入开发机上的编码代理
- 把耗时任务作为 Missions 委托给依赖感知的任务图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ## The AI Coding Cockpit for OpenCode
> L5: CodeNomad is a **native desktop, WebAssembly browser, and Android workspace for OpenCode V2** — built for developers
> L7: > OpenCode gives you the engine. CodeNomad gives you the cockpit.

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 2661 --> 2687
    line [2663, 2667, 2669, 2670, 2672, 2677, 2676, 2675, 2676, 2678, 2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685]
```

2026-11-10 2,663 → 2026-12-09 2,685（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `2949db973f7f` · [字段定义](../../DATASET.md)*
