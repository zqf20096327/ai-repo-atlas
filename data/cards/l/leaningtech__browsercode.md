# leaningtech/browsercode

⭐ 189 · Svelte · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/leaningtech/browsercode) · [官网](https://browsercode.io) · 组织维护

**在浏览器沙箱中运行 AI 编程 CLI 的 IDE**

BrowserCode 是基于 BrowserPod（WebAssembly 多语言沙箱）的浏览器端编码沙箱与 IDE，可在客户端运行未修改的 Claude Code、Codex CLI 和 Pi，并提供 Node.js、Rust、Python（预览）、Java（CheerpJ）、Go 等运行时，支持 bash/git/npm 等 CLI 工具、POSIX 式文件系统、URL 即时预览与 iframe 嵌入。通过 BYOK 方式接入各家 AI 提供商 API，出站网络仅限白名单主机。当前为 beta 版本，不支持原生二进制与 iOS/iPadOS，代理与 Node.js 项目需要支持 JSPI 的浏览器。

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

- 客户端运行未修改的 Claude Code、Codex CLI、Pi（BYOK）
- BrowserPod WASM 沙箱：Node.js v22、Rust、Python（预览）与 POSIX 式文件系统
- Java 经 CheerpJ、Go 经其工具链在浏览器内编译运行
- 通过查询字符串组合的 /embed iframe 嵌入

## 适用场景

- 在浏览器里直接试用 AI 编程代理而无需本地安装
- 克隆任意 GitHub 仓库到浏览器中运行与编辑
- 快速原型化代理生成的全栈应用并即时分享预览
- 把可运行的代码环境嵌入到其他网页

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-23"]
    y-axis "stars" 170 --> 190
    line [171, 172, 174, 178, 179, 181, 182, 183, 184, 185, 188, 189]
```

2026-11-24 171 → 2026-12-23 189（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `37899d4bb687` · [字段定义](../../DATASET.md)*
