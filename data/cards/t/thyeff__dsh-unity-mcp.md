# thyeff/dsh-unity-mcp

⭐ 23 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/thyeff/dsh-unity-mcp) · 个人维护 · 中文 README

**DSH 插件：让 AI Agent 通过 MCP 操控 Unity 编辑器**

CorderGamester/mcp-unity 在 DeepSeek Harness 上的封装插件：内置 mcp-unity 1.4.0 服务端，安装后 DSH 中的 Agent 即可获得 34 个 Unity 工具，覆盖场景管理、GameObject 操作、Prefab、测试运行、控制台日志读取等。通过 WebSocket（默认 8090 端口）连接编辑器内运行的网桥包，支持自动重连与配置 schema 校验。要求 DSH Desktop/CLI、Unity 2022.3+ 与 Node.js >= 24.9.0。无工具级审批保护，破坏性操作需依赖 DSH 的工具授权策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 mcp-unity 1.4.0 服务端，安装即用，零配置注册 MCP 服务端
- 34 个 Unity 工具：场景、GameObject、Prefab、测试、控制台日志等
- Unity 编辑器重启后自动重连（指数退避，最多 10 次）
- 可与 dsh-mcp-lens 渐进披露网关搭配以收敛常驻工具数

## 适用场景

- 让 DSH 中的 AI Agent 代为执行场景查看、GameObject 修改等 Unity 编辑器操作
- 通过自然语言驱动 Unity 游戏开发流程
- 长对话场景下借助 dsh-mcp-lens 降低工具清单的 token 占用

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: 本插件是 CoderGamester/mcp-unity（MIT）在 DeepSeek Harness 上的封装：内置 mcp-unity **1.4.0** 服务端，安装即用，无需手动编辑 `cordis.patch.yml`。
> L28: - **零配置接入**：安装插件即自动注册 MCP 服务端，无需手写任何配置

## 星数曲线

```mermaid
xychart-beta
    title "thyeff/dsh-unity-mcp 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 22, 23, 23]
```

2026-11-21 21 → 2026-12-20 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5e683570a28c` · [字段定义](../../DATASET.md)*
