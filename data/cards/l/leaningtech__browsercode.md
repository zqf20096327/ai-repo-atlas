# leaningtech/browsercode

⭐ 185 · Svelte · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/leaningtech/browsercode) · [官网](https://browsercode.io) · 组织维护

**在浏览器里通过 WASM 运行 AI 编码 CLI 的沙箱 IDE**

BrowserCode 是基于 BrowserPod（多语言 WebAssembly 沙箱）构建的浏览器端编码沙箱与 IDE：客户端运行未修改的 Claude Code、Codex CLI 与 Pi 等 AI 编码 CLI，并可在浏览器内克隆 GitHub 仓库、运行与预览 Vite/Next/Express 等框架，Java 项目经 CheerpJ 编译运行。无本地安装、无服务器、无云端算力；出站网络仅限白名单主机（npm registry、GitHub、主要 AI 提供商 API）。需支持 JSPI 的浏览器；Node/Rust/Python 项目要求 Chrome/Edge 137+ 等，暂不支持 iOS/iPadOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在浏览器客户端运行未修改的 Claude Code、Codex CLI 和 Pi
- BrowserPod WASM 沙箱运行 Node.js v22、Rust 与 Python (preview)，bash/git/npm 等命令行工具
- 浏览器内克隆 GitHub 仓库并即时预览，支持 Vite/Next/React/Vue 等框架与 CheerpJ Java 运行时
- 通过 iframe 嵌入外部页面，提供 llms.txt 供 AI 助手查阅用法

## 适用场景

- 在浏览器里快速试用 AI 编码 agent，无需本地安装
- 克隆任意 GitHub 仓库在沙箱中运行和编辑
- 即时原型化 agent 产出的全栈应用并分享预览
- 将 Java 或 Node 运行环境嵌入自己的网站页面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  Run AI coding CLIs and frameworks in the browser
> L32: BrowserCode started out as a way to run AI coding CLIs entirely client-side. It's since grown into a full IDE: alon
> L34: BrowserCode 2.2.0 is our latest beta release. It runs a full code editor, development environment and unmodified ve

## 星数曲线

```mermaid
xychart-beta
    title "leaningtech/browsercode 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 163 --> 187
    line [165, 166, 167, 169, 170, 171, 172, 174, 178, 179, 181, 182, 183, 184, 185, 185]
```

2026-11-18 165 → 2026-12-17 185（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `860530c003bc` · [字段定义](../../DATASET.md)*
