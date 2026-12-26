# artokun/comfyui-mcp-panel

⭐ 155 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 个人维护 · 中文 README

**嵌入 ComfyUI 侧边栏的 AI 代理面板：自然语言驱动画布**

comfyui-mcp 项目的面板 UI，为 ComfyUI 提供内嵌于侧边栏的自主 AI 代理：代理运行在用户自己的 Claude 或 ChatGPT 订阅上（无需 API key），可读取实时画布、添加/连接/编辑节点、一键加载工作流、通过 ComfyUI Manager 安装自定义节点并自动重启续接任务，所有画布编辑可 Ctrl+Z 撤销。工具通过固定 `panel_*` 允许列表暴露（无任意 JS）。面板 UI 与提示支持 12 种语言，安装途径为 ComfyUI Manager 或 git 克隆至 custom_nodes，需 Node ≥ 22 用于提供商 CLI 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理通过固定 panel_* 允许列表实时编辑画布，全部可 Ctrl+Z 撤销
- Claude / ChatGPT 双后端，运行于用户自身订阅（无需 API key）
- 自主安装自定义节点→重启 ComfyUI→自动重连续接任务
- 面板 UI 支持 12 种语言并跟随 ComfyUI 语言设置

## 适用场景

- 用自然语言让代理搭建并运行 Flux txt2img 等工作流
- 把已有工作流一键转换为可发布的一键运行 App
- 让代理按模型家族安装节点包并自动布线工作流
- 回滚任意历史消息处的代码或会话状态

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L66: |**Live-canvas building**|The agent adds, wires, moves, retitles, colors, collapses, groups, and lays out nodes on 

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 142 --> 156
    line [143, 144, 145, 146, 147, 148, 149, 151, 153, 155]
```

2026-11-27 143 → 2026-12-26 155（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `67734b1783e6` · [字段定义](../../DATASET.md)*
