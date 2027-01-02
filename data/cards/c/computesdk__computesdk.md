# computesdk/computesdk

⭐ 325 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/computesdk/computesdk) · [官网](https://www.computesdk.com) · 组织维护

**为 agent 与 CI 在多个沙箱提供商间路由代码执行**

ComputeSDK 提供一个沙箱路由层：通过 CLI、TypeScript SDK、REST 或 MCP 在隔离沙箱中运行生成的代码、测试与脚本，支持自动选择提供商、手动指定或设置回退顺序，可用托管计算或自带提供商密钥（BYOK）。另有 Actions 功能在同一路由器上运行支持的 GitHub 工作流。通过 npx CLI 初始化并安装 agent 技能，沙箱按使用计费直至销毁或到期。MIT 许可的开源 SDK，各提供商适配器独立成包。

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

- 沙箱路由：自动选择提供商、手动指定或设置回退顺序，支持托管计算与 BYOK
- 通过 CLI、TypeScript SDK、REST API 与 MCP 服务器多种方式接入
- init 命令将 MCP 服务器添加到 Claude Code、Codex、Cursor 等编程助手
- Actions 在同一路由器上运行 GitHub 工作流并支持日志/工件/重跑

## 适用场景

- 让 AI agent 在隔离沙箱中安全执行生成的代码
- 为 GitHub 工作流配置沙箱执行并查看日志与工件
- 在应用中通过 TypeScript SDK 创建和管理沙箱实例

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  Run agent code and GitHub workflows across sandbox providers. We handle the compute.
> L24: - **Sandbox Router** runs generated code, tests, and scripts in isolated sandboxes. Use the `compute` CLI, TypeScri
> L35: Signs you in, adds the ComputeSDK MCP server to Claude Code, Codex, Cursor and Factory Droid, and installs the agen

## 星数曲线

```mermaid
xychart-beta
    title "computesdk/computesdk 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 302 --> 327
    line [304, 305, 306, 307, 308, 311, 312, 313, 314, 316, 318, 320, 321, 323, 324, 325, 325]
```

2026-12-04 304 → 2027-01-02 325（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d2c8dc45189a` · [字段定义](../../DATASET.md)*
