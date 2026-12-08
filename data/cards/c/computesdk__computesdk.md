# computesdk/computesdk

⭐ 306 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/computesdk/computesdk) · [官网](https://www.computesdk.com) · 组织维护

**为应用与 agent 提供沙箱运行他人代码的路由工具包**

ComputeSDK 是一个沙箱路由与执行工具包，支持通过 CLI、TypeScript SDK 或 API 在隔离沙箱中运行生成的代码、测试与脚本，可自动选择 provider、手动指定或设置回退顺序，支持托管计算或自带 provider 密钥（BYOK）。另提供 Actions 功能在同类路由上运行 GitHub 工作流，支持查看日志、下载产物与重跑失败任务。提供 agent skills 安装（含 MCP server 接入）。创建沙箱需可用额度或配置 BYOK 路由，沙箱持续计费直到销毁或到期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sandbox Router：通过 CLI、TypeScript SDK 或 API 在隔离沙箱运行代码
- 支持 provider 自动选择、手动指定与回退顺序，以及 BYOK 模式
- 提供 MCP server 与 agent skills 安装方式（npx skills add）
- Actions 支持在沙箱 provider 上运行 GitHub 工作流

## 适用场景

- 在应用或 agent 中安全执行 AI 生成的代码
- 按回退顺序在多个沙箱 provider 之间路由执行
- 在沙箱 provider 上运行 GitHub 工作流并管理产物

## 场景标签

 · 领域:AI 基础设施/代码执行沙箱

## 证据(README 行号)

> L9:  Run agent code and GitHub workflows across sandbox providers. We handle the compute.
> L24: - **Sandbox Router** runs generated code, tests, and scripts in isolated sandboxes. Use the `compute` CLI, TypeScri

## 星数曲线

```mermaid
xychart-beta
    title "computesdk/computesdk 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 288 --> 307
    line [289, 290, 291, 292, 297, 298, 300, 301, 302, 303, 304, 305, 304, 305, 306, 306]
```

2026-11-08 289 → 2026-12-08 306（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6ff55176e4bc` · [字段定义](../../DATASET.md)*
