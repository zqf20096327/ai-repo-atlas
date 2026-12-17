# NeuralNomadsAI/CodeNomad

⭐ 2,683 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**OpenCode 的桌面/浏览器/移动工作台，管理 AI 编码会话**

面向跨项目、长会话与 Git worktree 工作流的开发者工作区，围绕 OpenCode V2 引擎构建：提供项目多标签与多窗口、嵌套会话与全历史时间线导航、会话分叉、依赖感知的任务（Missions）编排、富文本对话与 Mermaid/差异渲染、文件附件与 @ 引用、语音输入与语音对话、远程访问（桌面/WebAssembly/移动端，支持 OpenTunnel 中继配对）。桌面包内置 Rust 后端 `codenomad-rs` 与 OpenCode 插件，运行无需 Node.js。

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

- 嵌套会话、全历史时间线导航与会话分叉
- Missions：依赖感知的一次性/定时/事件驱动任务编排
- Git worktree 创建与切换，Git 变更与提交历史内嵌查看
- 桌面/WebAssembly 浏览器/Android/iOS 多端远程访问与 OpenTunnel 配对

## 适用场景

- 在多个项目间切换并保持 AI 编码会话不中断
- 把长时间任务交给 Missions 按计划或事件触发执行
- 在手机或浏览器上远程接入开发机上的编码会话
- 在终端里搭配 VSCode Server 或 ttyd 作为 SideCar 标签页

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeNomad is a **desktop, browser, and mobile workspace for OpenCode V2** — built for developers who work across pro
> L91: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.5.1** recommended). Newer or custom version labels undergo a
> L152: - **OpenCode V2** — **2.4.2** minimum, **2.5.1** recommended. Install or select it through setup or provide a comp

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2674 --> 2687
    line [2676, 2675, 2676, 2678, 2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2683]
```

2026-11-18 2,676 → 2026-12-17 2,683（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `46a21b138b06` · [字段定义](../../DATASET.md)*
