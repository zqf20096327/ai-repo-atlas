# architects-toolkit/SmartHopper

⭐ 36 · C# · LGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/architects-toolkit/SmartHopper) · [官网](https://smarthopper.xyz) · 组织维护

**把 AI 组件嵌入 Grasshopper3D 的插件，为参数化设计接入多模型**

面向 Grasshopper3D（Rhino 参数化建模）的开源插件，提供 80+ AI 工具与 90+ 组件，三种使用方式：数据流内原生 AI 组件（Text/Image/File/Web to AI → AI to Text/Number/JSON/Script 等）、可自定义系统指令的画布 Agent 助手（可读取组件、诊断报错、分阶段审查画布修改并支持 Ctrl+Z 撤销）、内置 MCP Server 供外部 Agent 连接。项目还创建 GhJSON/GhPATCH 两种 JSON 格式定义与补丁。需 Rhino 8/9，云模型需 API key，本地模型需 Ollama/LocalAI 服务器。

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

- 90+ 原生 Grasshopper AI 组件，输出原生类型数据
- 分阶段画布审查与 Ctrl+Z 撤销的 Agent 助手
- 内置 MCP Server，供 Claude Desktop/Cursor 等外部 Agent 连接
- 8 家提供商支持，含 Ollama/LocalAI 本地离线运行

## 适用场景

- 在 Grasshopper 参数化定义中直接调用 AI 生成脚本或过滤列表
- 让画布助手诊断组件运行错误并审查修改
- 通过 MCP 让外部 Agent 检查和提议画布编辑
- 离线工作站用本地模型完成 AI 辅助设计

## 场景标签

`AI 助手` `编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # SmartHopper - AI-Powered Tools and Assistant for Grasshopper3D
> L18: **80+ AI tools · 90+ Grasshopper components · 8 AI providers · MCP Server**
> L22: - **Native parametric components — AI inside your data flow, not just on top of it.** Most AI tools only talk to th

## 星数曲线

```mermaid
xychart-beta
    title "architects-toolkit/SmartHopper 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2396a5365bb4` · [字段定义](../../DATASET.md)*
