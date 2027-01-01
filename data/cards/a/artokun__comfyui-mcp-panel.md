# artokun/comfyui-mcp-panel

⭐ 155 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 个人维护

**嵌入 ComfyUI 侧边栏的 AI agent 面板，用自然语言驱动画布**

comfyui-mcp 项目的面板 UI：在 ComfyUI 侧边栏内运行自主 AI agent，通过固定的 panel_* 允许清单命令在用户正在查看的画布上添加、连线、布局节点，全部编辑可用 Ctrl+Z 撤销。agent 运行在用户自己的 Claude 或 ChatGPT 订阅上（经 Claude CLI / Codex CLI 登录，无需 API key）；各 provider 经同一回环端口上的编排器共享一套工具面。附带 12 语言翻译、CivitAI 浏览器、训练向导、workflow 聊天历史持久化、一键将 workflow 转为微应用等功能。限制：Codex 后端曾因工具预算问题丢弃画布工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言添加节点并接线，编辑经 LiteGraph 变更追踪可 Ctrl+Z 撤销
- Claude / ChatGPT 双 provider，用自有订阅运行，无需 API key
- 一键 workflow/安装包加载、代码/会话回滚、自动安装自定义节点并重连
- 面板与提示全量翻译 12 种语言，含 RTL 支持

## 适用场景

- 用自然语言让 agent 搭建并运行 Flux 文生图工作流
- 通过 agent 一键安装自定义节点与模型族安装包
- 把已有 workflow 打包成一键运行的微应用

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L66: |**Live-canvas building**|The agent adds, wires, moves, retitles, colors, collapses, groups, and lays out nodes on 

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2027-01-01"]
    y-axis "stars" 144 --> 156
    line [145, 146, 147, 148, 149, 151, 153, 155, 155]
```

2026-12-02 145 → 2027-01-01 155（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4937323c2326` · [字段定义](../../DATASET.md)*
