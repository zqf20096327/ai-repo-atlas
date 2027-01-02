# yanstd888/9routerx-vscode

⭐ 65 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/yanstd888/9routerx-vscode) · [官网](https://github.com/yanstd888/9routerx) · 个人维护

**面向开发者的 VS Code 扩展：将本地 9RouterX 网关模型接入编辑器**

9RouterX VS Code 扩展是自托管 OpenAI 兼容网关 9RouterX 的客户端：注册 languageModelChatProviders 使本地网关的模型出现在 VS Code 原生模型选择器中，状态栏项报告网关可达性与模型数，命令可打开 20128 端口的网关仪表盘，并可配置 baseUrl、API key 与路由目标模型/组合。路由、故障转移与预算由网关本体（单个 Go 二进制）完成。安装需从源码构建 VSIX，依赖 Node.js 22 与 VS Code ^1.90.0，且需本地运行中的网关与 sk- 前缀 API key。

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

- 网关模型接入 VS Code 原生模型选择器（含 Copilot Chat）
- 状态栏显示网关可达性与模型数量，点击打开仪表盘
- 可配置 baseUrl、API key 与目标模型/组合名
- 网关本体为单 Go 二进制，含故障转移与 per-key 预算

## 适用场景

- 让 VS Code 编码助手经本地 9RouterX 网关路由请求
- 在原生模型选择器中切换网关提供的订阅/低价/免费模型
- 通过状态栏与仪表盘监控本地网关运行状态

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L6: health and model count. It is a small companion extension for developers who run
> L11: free models with automatic failover. This extension is a thin client for that
> L12: gateway; the gateway does the routing, failover, and budgeting.

## 星数曲线

```mermaid
xychart-beta
    title "yanstd888/9routerx-vscode 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 71
    line [31, 41, 50, 54, 55, 59, 63, 64, 68, 67, 66, 65, 65]
```

2026-12-06 31 → 2027-01-02 65（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8518b985351d` · [字段定义](../../DATASET.md)*
