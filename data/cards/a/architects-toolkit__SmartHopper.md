# architects-toolkit/SmartHopper

⭐ 36 · C# · LGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/architects-toolkit/SmartHopper) · [官网](https://smarthopper.xyz) · 组织维护

**给 Grasshopper3D 用户的 AI 参数化组件与画布助手插件**

以 Grasshopper3d 插件形式将 AI 接入参数化建模流程：提供 90+ 原生组件（Text/Image/File to AI 输入、AI to Number/JSON/Script 等类型化输出），带可定制的 agentic 画布助手（80+ 工具、分步 diff 审查、Ctrl+Z 撤销），并内置 MCP 服务器供 Claude Desktop/Cursor/VS Code 等外部 agent 操作画布。支持 8 家云端与本地（Ollama/LocalAI）提供商，API 密钥以 OS 加密存储。需 Rhino 8/9（Windows/macOS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生参数化组件：AI 输出直接接入 Grasshopper 数据树，无需字符串解析
- 分步画布审查与 Ctrl+Z 撤销的 agent 编辑管线
- 内置本地 MCP 服务器，供外部 agent 审阅与提案画布编辑
- 创建 GhJSON/GhPatch 人类可读格式，兼容 Git 版本控制

## 适用场景

- 在 Grasshopper 定义中嵌入 AI 调用做文本、图像、脚本生成
- 让画布助手诊断组件运行错误并分步修改定义
- 通过 MCP 让 Claude/Cursor 等外部 agent 操作参数化模型
- 离线本地模型环境下保持隐私地使用 AI 功能

## 场景标签

`代码生成` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Embed AI directly inside your definitions with **native parametric components**, work alongside a **customizable ag
> L45: Click the **SmartHopper** button on the Grasshopper canvas (or drop an **AI Chat** component into your file) to ope
> L51: Start the **SmartHopper MCP Server** component to expose your canvas over a local, token-protected Model Context Pr

## 星数曲线

```mermaid
xychart-beta
    title "architects-toolkit/SmartHopper 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-25 35 → 2026-12-24 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0f3f13b3236f` · [字段定义](../../DATASET.md)*
