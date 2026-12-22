# NeuralNomadsAI/CodeNomad

⭐ 2,717 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**给开发者的 OpenCode 原生 Rust 客户端与工作区**

基于 Rust 与 Rune UI 框架的 OpenCode 桌面/网页/移动端工作区，单一代码库编译到 Windows、macOS、Linux、WebAssembly 浏览器、Android 与 iOS，运行时无需 Electron、Chromium 或 Node.js。功能包括多后端工作区（本地与远程服务器通过 HTTPS 或 OpenTunnel 配对）、递归 Missions 任务树、会话与全历史搜索、Git worktree 管理、嵌入式 WebView 预览、语音输入与面板扩展。依赖 OpenCode V2 2.4.2+ 作为会话引擎，提供桌面安装包与 `codenomad-rs` 独立服务器安装脚本。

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

- 单一 Rust 代码库覆盖 Windows/macOS/Linux/Web/Android/iOS 六端
- 递归 Missions：无头任务树协调多个 OpenCode 会话
- 本地与多个远程后端在同一窗口内以标签页共存
- Git worktree 创建/切换与会话家族跨 checkout 迁移

## 适用场景

- 在一个界面里管理多个项目的 AI 编码会话与历史记录
- 通过配对链接在手机上连接远程服务器继续工作
- 把长时间任务交给 Missions 任务树后台执行
- 在桌面内预览并让 agent 操作嵌入式 WebView

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **CodeNomad 2.0** is a native **Rust** desktop, web, and mobile workspace for OpenCode, combining a GPU-accelerated 
> L103: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.6.6** recommended). Newer or custom version labels undergo 

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 2677 --> 2720
    line [2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691, 2711, 2712, 2717]
```

2026-11-23 2,680 → 2026-12-22 2,717（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4fde925ceaed` · [字段定义](../../DATASET.md)*
