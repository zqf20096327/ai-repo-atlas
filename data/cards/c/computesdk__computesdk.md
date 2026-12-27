# computesdk/computesdk

⭐ 324 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/computesdk/computesdk) · [官网](https://www.computesdk.com) · 组织维护

**为 agent 代码执行与 CI 任务路由沙箱计算的开发者 SDK**

ComputeSDK 提供一个沙箱路由层：通过 CLI、TypeScript SDK 或 REST API 在隔离沙箱中运行 agent 生成的代码、测试与脚本，支持自动选择 provider、手动指定或设置回退顺序，可选托管计算或自带 provider 密钥（BYOK）。同一路由还运行 GitHub Actions 工作流（查看日志、下载产物、重跑失败任务）。提供 npm 安装的 CLI、TypeScript SDK、MCP server 连接 AI 助手，以及 npx 安装的 agent skills。创建沙箱需要可用额度或配置 BYOK 路由。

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

- 沙箱路由：自动选择 provider、手动指定或回退顺序，支持托管计算与 BYOK
- 通过 CLI、TypeScript SDK、REST API 与 MCP server 四种方式使用
- 同一路由运行 GitHub 工作流：日志、产物、失败重跑
- 提供 npx skills add 安装的 agent 技能包

## 适用场景

- 为 AI agent 提供隔离的代码执行沙箱
- 在多个沙箱 provider 之间做路由与回退
- 把本地项目同步到沙箱中运行测试
- 通过 MCP 将沙箱能力接入 AI 助手

## 场景标签

 · 领域:AI 基础设施/沙箱与代码执行

## 证据(README 行号)

> L9:  Run agent code and GitHub workflows across sandbox providers. We handle the compute.
> L24: - **Sandbox Router** runs generated code, tests, and scripts in isolated sandboxes. Use the `compute` CLI, TypeScri

## 星数曲线

```mermaid
xychart-beta
    title "computesdk/computesdk 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 300 --> 326
    line [302, 303, 304, 305, 304, 305, 306, 307, 308, 311, 312, 313, 314, 316, 318, 320, 321, 323, 324]
```

2026-11-28 302 → 2026-12-27 324（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e3869021f411` · [字段定义](../../DATASET.md)*
