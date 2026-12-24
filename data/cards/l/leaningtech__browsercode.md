# leaningtech/browsercode

⭐ 189 · Svelte · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/leaningtech/browsercode) · [官网](https://browsercode.io) · 组织维护

**浏览器内运行 AI 编程 CLI 的 WASM 沙箱 IDE**

基于 BrowserPod（多语言 WebAssembly 沙箱）的浏览器端开发环境，可在客户端运行未修改的 Claude Code、Codex CLI 和 Pi，并通过 IDE 直接启动与预览 Node.js、Go、Rust（预览）、Python（预览）及 CheerpJ 运行的 Java 项目。提供 POSIX 风格文件系统、bash/git/npm 等命令行工具、仅允许白名单主机的出站网络，以及 iframe 嵌入能力。采用 BYOK 方式接入 AI 提供商；当前为 beta 版，需支持 WASM JSPI 的桌面浏览器。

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

- 浏览器内客户端运行 Claude Code、Codex CLI 与 Pi，无需服务器与云算力
- 多语言运行时：Node.js/Go（Rust、Python 预览），Java 经 CheerpJ 编译运行
- 仅放行 npm registry、GitHub 与主要 AI 提供商 API 的出站网络白名单
- 通过 /embed 与查询串参数组合嵌入任意页面

## 适用场景

- 在浏览器中原型化 AI agent 生成的全栈应用并即时预览
- 克隆任意 GitHub 仓库在浏览器内运行与编辑
- 将可运行的代码环境嵌入自己的网站页面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  BrowserCode is a browser-based playground for fast-prototyping full-stack apps and sharing them instantly. It runs
> L34: BrowserCode started out as a way to run AI coding CLIs entirely client-side. It's since grown into a full IDE: alon
> L36: BrowserCode 3.0.0 is our latest beta release. It runs a full code editor, development environment and unmodified ve

## 星数曲线

```mermaid
xychart-beta
    title "leaningtech/browsercode 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 171 --> 190
    line [172, 174, 178, 179, 181, 182, 183, 184, 185, 188, 189, 189]
```

2026-11-25 172 → 2026-12-24 189（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c25f8d054baf` · [字段定义](../../DATASET.md)*
