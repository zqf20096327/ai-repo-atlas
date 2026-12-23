# FunplayAI/funplay-unity-mcp

⭐ 338 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/FunplayAI/funplay-unity-mcp) · 组织维护 · 中文 README

**让 AI 助手直接操作 Unity Editor 的 MCP 服务器**

Unity Editor 的 MCP 服务器（Unity Package Manager 包），通过 execute_code、场景创建、脚本生成、输入模拟、截图、运行时校验与 Play Mode 自动化等工具，让 Claude Code、Cursor、Kimi Code、LM Studio 等客户端在运行中的 Unity 项目内执行操作。支持每项目独立端口、Core/Lite/Full 三档工具暴露、一键客户端配置写入与内置项目 Skills。仅限 Editor 内运行，MIT 许可。安装方式为 UPM Git URL 或 OpenUPM。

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

- 为 AI 客户端提供 execute_code、输入模拟、截图、Play Mode 自动化等编辑器工具
- 一键为 Claude Code、Cursor、VS Code、Kimi、Trae 等客户端写入 MCP 配置
- Core/Lite/Full 三档工具暴露与 token 成本估算
- 每项目独立端口与 Experimental Broker Mode 保持重编译期间连接

## 适用场景

- 用一句自然语言让 AI 在 Unity 中搭建完整游戏场景与脚本
- 让 AI 助手执行编辑器自动化与运行时校验
- 多 Unity 项目并行开发时分别接入 MCP 客户端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Funplay MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor, 
> L69: **Menu: Funplay → MCP Server** to start the server.
> L87: Tool counts depend on the project. With the Input System enabled, the standard Core/Full lists have 40/185 tools. L

## 星数曲线

```mermaid
xychart-beta
    title "FunplayAI/funplay-unity-mcp 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-19", "2026-12-23"]
    y-axis "stars" 329 --> 342
    line [330, 331, 332, 334, 336, 337, 338, 339, 340, 341, 339, 338, 338]
```

2026-11-24 330 → 2026-12-23 338（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `33af414c7a69` · [字段定义](../../DATASET.md)*
