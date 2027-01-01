# miantiao-me/ada

⭐ 384 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/miantiao-me/ada) · [官网](https://ada.agi.li) · 个人维护

**无头终端/编辑器/CI 编码 Agent，单一 Go 二进制**

Ada 是一个面向终端、编辑器与 CI 的无头 AI Agent，以单个 Go 二进制分发，提供 CLI 与原生 Agent Client Protocol（ACP）支持。用户自选模型、工具与权限；通过 profile 控制工具访问（tiny 无工具、research 只读、coding 可编辑文件并运行命令），支持子代理、MCP、插件、钩子，并提供 Node.js、Python、Go SDK 与 HTTP 接口。安装覆盖 Homebrew、npm/npx/mise 与独立安装脚本，凭证经环境变量或 `ada login` 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Go 二进制，含 CLI 与原生 ACP 支持
- profile 分级控制工具权限（tiny/research/coding）
- 支持 MCP、子代理、插件与钩子
- 提供 Node.js、Python、Go SDK 与 HTTP 接口

## 适用场景

- 在终端让 Agent 排查 bug、修复并重跑失败的测试
- 以只读模式审查最近的代码改动
- 在 CI 流水线中无头运行 Agent 任务
- 通过 ACP 在编辑器中接入该 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Ada is a headless agent for your terminal, editor and CI. Ask it to trace a bug, compare documents or run tests. You
> L59: - CLI, CI and ACP · Node.js, Python and Go SDKs · HTTP

## 星数曲线

```mermaid
xychart-beta
    title "miantiao-me/ada 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 377 --> 385
    line [378, 383, 384]
```

2026-12-28 378 → 2027-01-01 384（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e5647057ba61` · [字段定义](../../DATASET.md)*
