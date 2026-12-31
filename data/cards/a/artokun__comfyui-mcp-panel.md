# artokun/comfyui-mcp-panel

⭐ 155 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 组织维护

**ComfyUI 侧边栏 AI 代理面板：自然语言驱动画布编辑**

嵌入 ComfyUI 侧边栏的代理面板，属 comfyui-mcp 项目的一部分。用户选择 Claude 或 ChatGPT 订阅作为后端，后台编排器（默认 ws://127.0.0.1:9199 环回端口）通过固定 panel_* 工具白名单在画布上添加、连线、布局节点，所有编辑可用 Ctrl+Z 撤销；支持一键工作流加载、自定义节点安装后自动重启续接、会话回滚、工作流转微应用及持久化聊天历史。面板支持 12 种语言，经 ComfyUI Manager 或 git 安装。不同后端对工具的接收程度不一致，README 专门说明此类差异与处理方式。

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

- 自然语言驱动画布：panel_* 固定白名单工具，所有编辑可 Ctrl+Z 撤销
- Claude/ChatGPT 订阅直连，无需 API key
- 一键工作流/安装包加载，安装自定义节点后自动重启并续接任务
- 12 种语言界面，含 RTL 与各语言复数规则

## 适用场景

- 用对话让代理在 ComfyUI 画布上搭建并运行 txt2img 等工作流
- 把已有工作流一键封装为可发布的微应用
- 通过代理安装自定义节点并自动完成重启续接

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L66: |**Live-canvas building**|The agent adds, wires, moves, retitles, colors, collapses, groups, and lays out nodes on 

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 144 --> 156
    line [145, 146, 147, 148, 149, 151, 153, 155, 155]
```

2026-12-01 145 → 2026-12-31 155（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `9e759a86cd24` · [字段定义](../../DATASET.md)*
