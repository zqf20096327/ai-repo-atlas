# FunplayAI/funplay-unity-mcp

⭐ 339 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/FunplayAI/funplay-unity-mcp) · 组织维护 · 中文 README

**Unity 编辑器的 MCP 服务器，让 AI 客户端操作 Unity 工程**

以 Unity 包（UPM）形式安装的 Unity Editor MCP 服务器，在编辑器内启动后通过本地 HTTP 端点向 AI 客户端暴露工具，覆盖场景创建、脚本生成、execute_code、输入模拟、截图、Play Mode 自动化与性能分析。提供一键客户端配置，可为 Claude Code、Cursor、Kimi Code、LM Studio、VS Code、Trae、Kiro、Codex、OpenCode、DeepSeek Harness、Antigravity 等写入对应格式的 MCP 配置与项目 Skills。要求 Unity 2022.3+，MIT 许可，仅限编辑器内使用；支持每项目独立端口与实验性 Broker 模式。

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

- 一键为十余种 AI 客户端写入 MCP 配置与项目 Skills
- 工具覆盖场景/脚本/UI、execute_code、输入模拟、截图与 Play Mode 自动化
- 每项目独立派生端口，支持固定端口与实验性 Broker 模式
- 支持 core/full 工具暴露切换与执行密钥管理

## 适用场景

- 用一句话让 AI 助手在 Unity 中生成场景、脚本与 UI
- 在运行中的 Unity 工程内让 AI 执行代码与验证
- 为团队多种 AI 客户端统一配置 Unity MCP 连接
- Play Mode 下自动化输入模拟与性能分析

## 场景标签

 · 领域:游戏开发/开发工具

## 证据(README 行号)

> L16: Funplay MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor, 
> L32: - Install the Unity package from the Git URL
> L69: **Menu: Funplay → MCP Server** to start the server.

## 星数曲线

```mermaid
xychart-beta
    title "FunplayAI/funplay-unity-mcp 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-17"]
    y-axis "stars" 326 --> 342
    line [327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 339, 340, 341, 339, 339]
```

2026-11-18 327 → 2026-12-17 339（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5a0521971a7a` · [字段定义](../../DATASET.md)*
