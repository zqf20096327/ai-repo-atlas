# peiyucn/dsh-launcher-panel

⭐ 18 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/peiyucn/dsh-launcher-panel) · [官网](https://marketplace.visualstudio.com/items?itemName=peiyucn.dsh-launcher-panel) · 个人维护 · 中文 README

**在 VS Code 内启动并管理 DeepSeek Harness 的扩展面板**

VS Code 扩展，通过 dsh 的公共入口（pnpm 托管安装或源码 checkout）启动 DeepSeek Harness，并在内置浏览器打开其 Web UI。功能覆盖多实例管理（每实例独立 DSH_HOME 与端口）、检测非本启动器运行的 dsh 进程（只读）、版本检查与更新、DeepSeek 官方 API 状态与账户余额仪表盘、内置/系统浏览器选择。扩展本身不包含模型、dsh 或 API key，依赖 Node.js/pnpm 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多实例管理：每实例独立 DSH_HOME、profile 与自动分配端口
- 检测本机 systemd/docker/手动安装的 dsh 进程并以只读方式接入
- 仪表盘显示 DeepSeek 官方 API 状态、峰谷价格与账户余额
- pkg（pnpm 安装）与 source（clone+构建）两种运行模式

## 适用场景

- 在 VS Code 内一键启动/停止 DeepSeek Harness 并打开 Web UI
- 同时管理多个 dsh 实例并在 Remote-SSH 远程主机上使用
- 排查本机已有的 dsh 部署并只读查看其状态
- 查看 DeepSeek API 各模型的可用状态与计费价格

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Start **DeepSeek Harness** (dsh) inside VS Code and open its web UI in the built-in browser.
> L19: * **Loose coupling** — the extension starts dsh only through its public entry points (a launcher-managed pnpm insta

## 星数曲线

```mermaid
xychart-beta
    title "peiyucn/dsh-launcher-panel 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 12 --> 19
    line [13, 18, 18]
```

2026-11-23 13 → 2026-12-22 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8c8ce16f8f71` · [字段定义](../../DATASET.md)*
