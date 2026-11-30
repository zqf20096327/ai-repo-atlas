# leaningtech/browsercode

⭐ 174 · Svelte · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/leaningtech/browsercode) · [官网](https://browsercode.io) · 组织维护

**在浏览器中运行 AI 编码 CLI 的沙箱 IDE**

基于 BrowserPod（WebAssembly 多语言沙箱，支持 Node.js、Rust 与预览版 Python）的浏览器端编码环境，客户端运行未修改的 Claude Code、Codex CLI 与 Pi，并可在浏览器内启动和预览 Vite、Next、Nuxt 等框架项目。提供类 POSIX 文件系统、bash/git/npm 等命令行工具、受限出站网络白名单与 URL 即时预览；支持通过 iframe 嵌入其他站点。当前为 beta，不支持原生二进制与 iOS/iPadOS，agent 运行需支持 JSPI 的浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 客户端运行 Claude Code、Codex CLI 与 Pi，无需本地安装
- BrowserPod WebAssembly 沙箱内含 Node.js/Rust/Python 与 POSIX 式文件系统
- 出站网络限白名单（npm registry、GitHub、主流 AI provider API）
- 支持 iframe 嵌入（Java 用 CheerpJ 免隔离头）

## 适用场景

- 在浏览器里试用 AI 编码 CLI 而不安装任何东西
- 即时预览 agent 生成的全栈应用原型
- 将可运行的开发/agent 环境嵌入自己的网页
- 克隆 GitHub 仓库并在浏览器沙箱内运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  BrowserCode is a browser-based playground for fast-prototyping full-stack apps and sharing them instantly. It runs
> L34: BrowserCode 2.2.0 is our latest beta release. It runs a full code editor, development environment, and unmodified v

## 星数曲线

```mermaid
xychart-beta
    title "leaningtech/browsercode 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 141 --> 177
    line [148, 149, 150, 151, 152, 153, 144, 158, 162, 163, 164, 165, 166, 167, 169, 170, 171, 172, 174, 174]
```

2026-10-28 148 → 2026-11-30 174（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `30a19f3c128a` · [字段定义](../../DATASET.md)*
