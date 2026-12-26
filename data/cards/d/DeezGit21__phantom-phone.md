# DeezGit21/phantom-phone

⭐ 4 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/DeezGit21/phantom-phone) · 个人维护

**让 AI agent 自主操控真实 Android 手机的工具**

Phantom Phone 提供 gateway 服务器与 agent 运行时：agent 设定目标后，程序捕获屏幕（优先 UI 树，需要时用视觉 grounding），由视觉模型决定下一步，执行 tap/typing/swipe，校验结果并附截图证明。协议优先设计，手机侧 v1 走 ADB、v2 为 KMP 客户端；接入方式含零代码 CLI、原始 REST、Python 库与 MCP server（10 个工具）；每条路由需 bearer token，未设 token 时拒绝访问。Roadmap 含 Docker 打包与多应用会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种接入方式：CLI 自主循环、REST API、Python 库、MCP server（10 个标准工具）
- UI 树优先、视觉 grounding 兜底的屏幕感知机制
- bearer token 认证、fail-closed 网关、按流程分级自治
- mDNS 发现与无线调试配对，端点跨重启保存

## 适用场景

- 让 agent 在真实手机上端到端完成多步操作
- 通过 Claude Desktop 或 Cursor 以 MCP 工具控制手机
- 为自研 agent 运行时嵌入 perceive-act 循环

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Your AI agent, driving your Android phone — observe, decide, act, verify.**
> L9: An agent sets a goal; Phantom Phone captures the screen (UI tree first, vision
> L53: 4. **MCP** — `phantom-phone mcp` runs a stdio MCP server exposing the phone as

## 星数曲线

```mermaid
xychart-beta
    title "DeezGit21/phantom-phone 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `17adf63cc3c9` · [字段定义](../../DATASET.md)*
