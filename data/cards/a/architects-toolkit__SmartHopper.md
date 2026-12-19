# architects-toolkit/SmartHopper

⭐ 36 · C# · LGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/architects-toolkit/SmartHopper) · [官网](https://smarthopper.xyz) · 组织维护

**Grasshopper3D 的 AI 组件与画布助手插件，支持 8 家模型提供商**

面向 Grasshopper3D/Rhino 用户的开源插件，提供三种使用方式：嵌入参数化数据流的 AI 原生组件（Text/Image/File to AI → AI to Number/JSON/Script 等）、可访问 80+ AI 工具的画布 Agentic 助手（带分步审查与 Ctrl+Z 撤销）、以及向 Claude Desktop/Cursor 等外部 Agent 暴露画布的内置 MCP 服务器。连接 OpenAI、Anthropic、Gemini、DeepSeek 等 6 家云厂商（API 密钥经 OS 加密）或本机 Ollama/LocalAI 离线运行。要求 Rhino 8/9；通过 Rhino Package Manager、Food4Rhino 或手动解压安装；LGPL v3 许可，名称与商标另行管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90+ Grasshopper 组件，AI 输入/输出组件产出原生类型数据
- 分步画布审查与 Ctrl+Z 撤销的编辑管线
- 内置 MCP 服务器，本地 token 保护端点供外部 Agent 接入
- 支持 6 家云提供商与 Ollama/LocalAI 离线运行

## 适用场景

- 在 Grasshopper 定义内直接调用 AI 生成文本、脚本或图像
- 用画布助手诊断组件报错并分步应用修改建议
- 让外部 Agent（Claude Code/Cursor）通过 MCP 检查并提议画布编辑
- 无网络环境下用本机模型完成 AI 调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **80+ AI tools · 90+ Grasshopper components · 8 AI providers · MCP Server**
> L22: - **Native parametric components — AI inside your data flow, not just on top of it.** Most AI tools only talk to th
> L51: Start the **SmartHopper MCP Server** component to expose your canvas over a local, token-protected Model Context Pr

## 星数曲线

```mermaid
xychart-beta
    title "architects-toolkit/SmartHopper 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-19"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-20 35 → 2026-12-19 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1e0d0d03bb3d` · [字段定义](../../DATASET.md)*
