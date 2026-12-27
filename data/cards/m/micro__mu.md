# micro/mu

⭐ 448 · Go · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/micro/mu) · [官网](https://micro.mu) · 组织维护

**个人 AI 工作区：运行 agent、管理邮件笔记日历并生成小应用**

基于 Go Micro 构建的开源个人 AI 工作区，单个 Go 二进制包含服务器、Web 工作区与命令行客户端。核心机制：Services 暴露邮件、日程、文件、搜索等能力，Agents 处理请求与定时任务，Workflows 用 Markdown 描述可重复步骤，Apps 为任务提供界面（Studio 内可用提示词生成应用并分享链接）。基础服务无需配置模型即可使用，AI 功能需在设置中选择 provider（支持托管服务与本地推理服务器）。工具按 agent 权限受限访问，服务另通过 HTTP API 与 MCP 暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制集成服务器、Web 工作区与 CLI 客户端
- Studio 中用提示词生成小应用，可私密保留或分享链接
- Services/Agents/Workflows/Apps 四类构件，工具按权限受限访问
- HTTP API 与 MCP 对外暴露服务，附 TypeScript/Python SDK

## 适用场景

- 在个人工作区里通过助手查询日程、读邮件、记笔记
- 用提示词生成并分享小游戏或小工具
- 为重复性任务编写 Markdown 工作流定时运行
- 把外部助手接入自己的实例 MCP 端点

## 场景标签

`工作流自动化` `知识库管理` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: Run agents, give them access to tools and build small apps for the work you do.
> L34: For AI features, choose a provider during setup, in **Admin → Config** or with `mu setup`.

## 星数曲线

```mermaid
xychart-beta
    title "micro/mu 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 443 --> 449
    line [444, 445, 446, 447, 448, 448]
```

2026-12-16 444 → 2026-12-27 448（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3c8f266e641c` · [字段定义](../../DATASET.md)*
