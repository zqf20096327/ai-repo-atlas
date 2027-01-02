# Gentleman-Programming/gentle-shell-gpui

⭐ 908 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护

**AI 编码 agent 的原生桌面工作区：终端、文件、Git 与预览合一**

用 Rust 与 GPUI 构建的桌面应用，为 AI 编码 agent 提供原生宿主界面：每个 agent 标签页通过 RPC 协议启动并连接 Gentle Shell，而非重新实现它。提供 Command center 统一查看与回复多机器上的 agent 会话、平铺窗格、PTY 终端、文件树与 Git 图形操作、生成式 UI 面板（图表/表单/画布）、权限与配置档管理，以及 in-app 浏览器与移动/模拟器预览。agent 运行在 gentle-shell-server，关闭应用后继续运行，可经 SSH/Tailscale 从手机访问。跨 macOS/Windows/Linux，MIT 许可。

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

- Command center 汇总多机器 agent 会话并从单一输入框回复
- 经 Pi RPC 协议承载 Gentle Shell，权限、记忆、review 等能力原样运行
- 生成式 UI：agent 在对话中绘制图表/表单/看板并可回传编辑
- agent 运行于独立 server，支持手机 Web 应用远程查看与批准

## 适用场景

- 在一个窗口集中管理多台机器上的编码 agent 会话
- 边写代码边让 agent 修改文件、跑测试并审查改动
- 离开电脑后用手机继续跟进和批准 agent 任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L82: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'
> L177: - **Providers (🔑)**: sign in with a subscription or an API key from the app, as `/login` does.

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 102 --> 970
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743, 760, 764, 774, 783, 792, 802, 815, 825, 834, 841, 886, 892, 898, 898]
```

2026-12-07 174 → 2027-01-02 898（+724）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `becdadb1ca6c` · [字段定义](../../DATASET.md)*
