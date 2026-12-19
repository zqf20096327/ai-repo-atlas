# artokun/comfyui-mcp-panel

⭐ 151 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 个人维护 · 中文 README

**ComfyUI 侧边栏 AI Agent：自然语言驱动画布编辑与工作流搭建**

嵌入 ComfyUI 侧边栏的 agent 面板，属 comfyui-mcp 项目的 UI 层。用户选择 Claude 或 ChatGPT 订阅作为后端，面板启动本地后台编排器（loopback WebSocket），agent 通过固定 `panel_*` 工具白名单读取、增删、连线、调整画布节点，所有编辑可 Ctrl+Z 撤销；另支持一键加载工作流、安装自定义节点并自动重启、回滚会话、把工作流封装为微应用。要求 Node ≥ 22 与对应厂商 CLI 登录，不同后端收到的工具集可能因工具预算差异而不一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过固定 panel_* 白名单工具驱动实时画布，编辑均可 Ctrl+Z 撤销
- 运行于用户自身 Claude/ChatGPT 订阅，无需 API key
- 支持回滚代码/会话、安装自定义节点后自动重连续任务
- 面板 UI 支持 12 种语言，含 RTL 与复数规则处理

## 适用场景

- 用自然语言让 agent 搭建并运行 txt2img 等工作流
- 一键加载模型家族安装包并自动布好工作流
- 把常用工作流封装为一键运行的微应用
- 通过 agent 安装自定义节点并自动重启 ComfyUI

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L139: The agent drives the workflow you're viewing through a **fixed allowlist** of

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 140 --> 152
    line [141, 142, 143, 144, 145, 146, 147, 148, 149, 151, 151]
```

2026-11-20 141 → 2026-12-19 151（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ea75699b190f` · [字段定义](../../DATASET.md)*
