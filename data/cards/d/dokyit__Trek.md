# dokyit/Trek

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 组织维护

**开发者桌面端收件箱：并行运行多个编码 agent**

开源原生桌面应用（Rust + GPUI），把多个编码 agent 集中在一个收件箱里并行运行：支持 Claude Code、Codex、OpenCode 等 ACP agent，以及 API 密钥与本地模型作为后端。提供 git worktree 隔离、审批门控、线程分屏、内置终端/浏览器/iOS 模拟器工具，以及 iPhone 配套应用与 Android 浏览器遥控。提供 macOS/Windows 安装包、Linux AppImage/.deb（预览）及 iOS 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单收件箱并行运行多个编码 agent，线程可各用独立 git worktree
- 支持各厂商 CLI（沿用已有登录）与 API/本地模型两类后端
- 审批门控、逐回合撤销/重试/分叉与内置终端、浏览器等工具
- iPhone/iPad 配套应用与 Android 浏览器遥控，支持离席审批

## 适用场景

- 在同一台电脑上并行管理多个编码 agent 的任务线程
- 通过手机审批 agent 的执行请求
- 用本地模型配合 Trek 自带工具跑 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  Trek ADE is a free native desktop app that runs your coding agents from one inbox: Claude Code, Codex, OpenCode, C
> L143: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never copies or sen
> L179:  API and local models get Trek's own tools (read, edit, write, run) behind the same approval gates. A gateway, Lit

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-30"]
    y-axis "stars" 17 --> 41
    line [19, 28, 29, 31, 32, 34, 35, 36, 38, 39]
```

2026-12-01 19 → 2026-12-30 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7aca106a343a` · [字段定义](../../DATASET.md)*
