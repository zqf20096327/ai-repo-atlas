# carlosh7/blender-mcp

⭐ 32 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/carlosh7/blender-mcp) · [官网](https://github.com/carlosh7/blender-mcp/releases/latest) · 个人维护

**给 AI agent 提供的 Blender MCP 服务器，自然语言操控 3D 建模渲染**

通过 Model Context Protocol 将 Blender 接入各类 AI agent 的 MCP 服务器，由 Blender 插件与网关两部分组成：插件在 Blender 内运行 socket 服务，网关暴露 248 个类型化工具，覆盖建模、PBR 材质、几何节点、灯光相机、动画、物理、合成、UV、绑骨、3D 打印与 FBX/OBJ/glTF/STL 导出。支持 stdio、SSE/HTTP 与 REST 三种传输，含 AST 代码拦截、token 认证、限速与仅本机绑定等安全机制；需要 Blender 4.2+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 248 个 MCP 工具覆盖建模/材质/灯光/动画/物理/渲染全流程
- VLM 视觉反馈回路：agent 读取自身渲染结果并迭代
- 多传输方式：stdio、SSE/HTTP、REST，支持远程客户端
- 安全机制：AST 代码拦截、强制 token、localhost-only、限速

## 适用场景

- 用自然语言让 agent 建模、打光并渲染 3D 场景
- headless CI 中批量执行 Blender 渲染任务
- 为 3D 资产批量处理材质、UV 与导出

## 场景标签

 · 领域:3D 图形/开发工具

## 证据(README 行号)

> L9: **The most complete MCP server for Blender** — control Blender with natural language from any AI agent: Claude Code,
> L28: `blender-mcp-ultra` connects **Blender** (the free open-source 3D suite) to **LLM agents** through the **Model Cont
> L42: - 🤖 **Multi-provider** — OpenAI, Anthropic, Google, DeepSeek, Ollama (local)

## 星数曲线

```mermaid
xychart-beta
    title "carlosh7/blender-mcp 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 33
    line [22, 23, 24, 25, 27, 28, 29, 31, 32, 32]
```

2026-11-27 22 → 2026-12-26 32（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f365a8f3c3b` · [字段定义](../../DATASET.md)*
