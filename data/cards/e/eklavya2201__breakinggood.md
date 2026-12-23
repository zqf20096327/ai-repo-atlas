# eklavya2201/breakinggood

⭐ 21 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/eklavya2201/breakinggood) · 个人维护

**一条命令克隆仓库或逆向重建网页并跑起来的 CLI**

面向开发者的终端工具，两种模式：repo 模式对任意 git URL 做浅克隆、识别技术栈、扫描 lockfile 中的安装脚本与可疑依赖、生成 .env 并用 Docker 启动所需数据库后安装运行；site 模式用本地 Chrome/Edge 无头捕获页面截图、DOM、计算样式与 API 响应，交给模型生成 Vite + React + Tailwind v4 项目及 mock 服务器。repo 模式可无 AI 运行（启发式识别）；支持 MCP 协议被编码 agent 调用；限制包括无沙箱、登录页与重度反爬页面无法捕获。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- repo 模式运行依赖前扫描 lockfile 安装脚本与可疑包，高风险时停下询问
- site 模式捕获截图、DOM、计算样式与 XHR/fetch 响应后生成 Vite+React+Tailwind v4 项目
- 自动识别技术栈（npm/pnpm/yarn/bun、Python、Go、Rust、Java 等）并配置 .env
- 可作为 MCP server 被 Claude Code/Cursor 等 agent 调用 capture_site/scan_repo/clone_and_prepare

## 适用场景

- 快速把 GitHub 上感兴趣的仓库克隆、配置并在本地跑起来
- 运行陌生仓库前检查依赖中执行安装脚本的包，判断是否可安全运行
- 了解某个网页的实现方式并生成可运行的 React 重建版本
- 在编码 agent 里通过 MCP 让 AI 代为捕获网站或克隆仓库

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L71: 3. Hand all of that to the model and ask for a Vite + React + Tailwind v4
> L9: npx breakinggood https://some-website.com                # rebuild it as code, run it
> L44:  sure and you have an AI key set, it hands the README and file tree to the

## 星数曲线

```mermaid
xychart-beta
    title "eklavya2201/breakinggood 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `f480b172a0a9` · [字段定义](../../DATASET.md)*
