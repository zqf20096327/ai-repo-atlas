# eraygdev/reta-toolkit

⭐ 3 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/eraygdev/reta-toolkit) · 个人维护

**为开发者提供项目脚手架、密钥扫描与 AI 上下文导出的 CLI 工具箱**

单一二进制的跨平台（Linux/macOS/Windows）开发者工具箱，Go 编写、CGO_ENABLED=0、模板内嵌，核心命令无需额外运行时。功能包括项目脚手架与共享 Makefile、.env 生成与密钥同步、git pre-commit 密钥泄漏扫描、AI 上下文 Markdown 导出（含 token 估算与 .exportignore 规则）、AI 代码编辑的本地 Web Diff 审阅（支持 --undo/--redo）、可复用 prompt 剪贴板、项目快速跳转、端口管理与系统缓存清理。make/bash/git 仅在部分子功能中需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一跨平台二进制，模板与 Make 库内嵌，核心命令无运行时依赖
- make export 将源码导出为带 token 估算的 AI 就绪 Markdown
- reta apply 从文件/stdin/剪贴板读取 AI 编辑并在本地 Web Diff UI 审阅，支持撤销/重做
- pre-commit 钩子扫描 .env 文件、私钥与硬编码 API token

## 适用场景

- 初始化新项目时生成 .env 密钥并安装密钥泄漏检查钩子
- 把项目源码打包成 Markdown 交给 AI 工具作为上下文
- 审阅并应用 AI 生成的代码补丁，出错时可回退
- 在多个项目目录间快速搜索跳转并清理开发缓存

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: `reta` is a single-binary developer toolkit for **Linux, macOS, and Windows**. Built with `CGO_ENABLED=0` and embed
> L23: |`reta apply` (`reta a`)|Review AI code edits in a local Web Diff UI or clipboard HUD popup, with `--undo` / `--red
> L51: - **AI context exporter** — `make export`, `make export-code`, and `make export-c` export source files to Markdown 

## 星数曲线

```mermaid
xychart-beta
    title "eraygdev/reta-toolkit 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2a9aa9a23a8d` · [字段定义](../../DATASET.md)*
