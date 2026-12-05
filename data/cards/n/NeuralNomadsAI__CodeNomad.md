# NeuralNomadsAI/CodeNomad

⭐ 2,683 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**为 OpenCode 开发者提供桌面/浏览器 AI 编程工作台**

面向 OpenCode V2 引擎的桌面与浏览器工作区客户端：管理多项目标签、嵌套会话与全历史导航，集成 Git worktree 创建与变更审阅，提供文件附件、语音输入、MCP 连接与插件管理、浏览器预览等 SideCar 工具，支持远程访问（密码认证、HTTPS、OpenTunnel 中继）。桌面版含 Electron 与 Tauri 双构建并自带 Node 运行时；也提供 npm 服务器形态供浏览器访问。依赖 OpenCode V2（≥2.4.2）与 Git（缺失时进入降级目录模式）。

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

- Electron 与 Tauri 双桌面构建，覆盖 macOS/Windows/Linux
- 嵌套会话、会话分叉与时间线全历史导航
- Git worktree 管理与会话随迁、变更审阅
- 远程访问：密码认证 + HTTPS + OpenTunnel 中继免开端口

## 适用场景

- 跨多个项目并行管理 AI 编程会话
- 用 worktree 隔离多个 agent 任务并审阅改动
- 从浏览器或手机远程接入开发机上的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeNomad is a **desktop and browser workspace for OpenCode V2** — built for developers who work across projects, lo
> L61: Open a project folder, connect your model provider, and start a session. Git must be available to the CodeNomad bac
> L150: - **OpenCode V2** — 2.4.2 minimum, 2.4.3 recommended. Install/select it through desktop setup or provide a compati

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 2655 --> 2686
    line [2657, 2663, 2667, 2669, 2670, 2672, 2677, 2676, 2675, 2676, 2678, 2680, 2682, 2683, 2682, 2684, 2683, 2683]
```

2026-11-02 2,657 → 2026-12-05 2,683（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d4e5c7cc7def` · [字段定义](../../DATASET.md)*
