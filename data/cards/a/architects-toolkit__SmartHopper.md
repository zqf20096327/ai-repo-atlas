# architects-toolkit/SmartHopper

⭐ 36 · C# · LGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/architects-toolkit/SmartHopper) · [官网](https://smarthopper.xyz) · 组织维护

**为 Grasshopper3D 提供 AI 组件、画布助手与 MCP 服务的插件**

SmartHopper 是 Rhino/Grasshopper3D 的开源插件，把 AI 能力嵌入参数化建模流程：提供 90+ 原生 Grasshopper 组件（Text/Image/File/Web to AI 输入端与 AI to Text/Number/JSON/Script 等输出端），一个可访问 80+ 工具的画布 Agent 助手，以及内置 MCP 服务器供 Claude Desktop、Cursor、VS Code 等外部代理审阅并提交画布改动（分阶段 diff 审核与 Ctrl+Z 撤销）。支持 6 个云端与 2 个本地模型提供商，API 密钥经 OS 加密存储，可完全离线运行。需 Rhino 8.0 及以上，Windows/macOS 可用。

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

- 90+ 原生 Grasshopper 组件，AI 输出直接接入数据树与原生类型
- 画布 Agent 助手：读组件、诊断运行错误、搜索 McNeel/Ladybug 论坛、暂存画布改动
- 内置本地 token 保护的 MCP 服务器，供外部代理经审核管道提交改动
- 支持 8 个模型提供商，含 Ollama/LocalAI 离线本地运行

## 适用场景

- 在 Grasshopper 参数化定义中直接嵌入文本、图像、脚本生成能力
- 用 AI 助手诊断画布上组件的运行错误并逐项审核其改动
- 通过 MCP 让 Claude Desktop/Cursor 等外部代理操作 Grasshopper 定义
- 离线环境下用本地模型处理脚本生成与文档转 Markdown

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # SmartHopper - AI-Powered Tools and Assistant for Grasshopper3D
> L18: **80+ AI tools · 90+ Grasshopper components · 8 AI providers · MCP Server**
> L103: - **Rhino 8.0 or newer** on Windows or macOS

## 星数曲线

```mermaid
xychart-beta
    title "architects-toolkit/SmartHopper 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-20", "2026-11-26", "2026-12-09"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-10 34 → 2026-12-09 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7dc20a4b621d` · [字段定义](../../DATASET.md)*
