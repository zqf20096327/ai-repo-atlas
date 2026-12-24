# phosugar/caxa-mcp

⭐ 24 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/phosugar/caxa-mcp) · 个人维护 · 中文 README

**让大模型驱动 CAXA CAD 自动绘图的 MCP 服务端**

面向国产 CAD 软件「数码大方 CAXA CAD 电子图板」的 Model Context Protocol 服务端，通过 stdio 本地进程接入 Claude Desktop、Cursor、Codex 等 MCP 客户端。提供 11 个 MCP 工具，覆盖环境自检、图纸生成、图元与尺寸标注绘制、参数化零件（阶梯轴/法兰盘/底板）、窗口操作与截图导出；图层线型遵循 GB/T 14665、图框标题栏遵循 GB/T 10609.1。运行需在安装 CAXA 2023 的 Windows 机器上，窗口操作要求已登录且未锁屏的桌面。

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

- 11 个 MCP 工具，支持 stdio 接入多类客户端
- GB/T 14665 / GB/T 10609.1 国标图层、图框与标题栏
- 参数化一键生成阶梯轴、法兰盘、安装底板
- 为 Codex/VS Code/Claude/Cursor/OpenCode 生成各客户端配置

## 适用场景

- 用自然语言让 AI 在 CAXA 里生成国标机械图纸
- 批量参数化绘制阶梯轴、法兰盘等标准件
- 将 CAXA 绘图流程接入现有 MCP 客户端工作流

## 场景标签

 · 领域:工业 CAD 自动化

## 证据(README 行号)

> L9:  全球首个面向国产工业 CAD 软件「数码大方 CAXA CAD 电子图板」的 Model Context Protocol (MCP) 服务端。
> L26: - **11 个 MCP 工具**，支持环境自检、图纸生成、CAXA 窗口操作和原分辨率截图。
> L53: ## 安装一次 供多个 Agent 使用

## 星数曲线

```mermaid
xychart-beta
    title "phosugar/caxa-mcp 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 15 --> 25
    line [16, 17, 16, 17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-25 16 → 2026-12-24 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0a65b6fc2840` · [字段定义](../../DATASET.md)*
