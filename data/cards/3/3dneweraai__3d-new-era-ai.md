# 3dneweraai/3d-new-era-ai

⭐ 448 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/3dneweraai/3d-new-era-ai) · [官网](https://3dneweraai.github.io/3d-new-era-ai/) · 个人维护

**通过对话让 AI 帮你画户型、摆家具、渲染照片的开源家装编辑器**

用 Rust 编写的开源家装与户型编辑器，提供桌面应用、浏览器版与内嵌 MCP 服务器三种使用方式；用户通过 Claude、ChatGPT 等客户端经 MCP 协议驱动编辑器画墙、布置家具、检查采光与动线、渲染照片，也可手绘并与人或 AI 同时编辑同一项目。功能含定制家具切割清单、按建筑规范的检查、建材用量清单、水电路规划，支持 PDF/SVG/DXF/GLB/OBJ 导出、多语言与协作，可打开 Sweet Home 3D 项目。内置助手默认按量计费，也可自备 API key 或接本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器（本地 7878 端口与托管地址），AI 客户端可实时驱动编辑器
- 扫描平面图自动识别墙体，可打开 Sweet Home 3D 项目
- 按建筑规范检查轮椅通行、厨房布局与采光并给出修改建议
- 输出家具切割清单、建材购物清单，支持多人与插件扩展（HTTP API）

## 适用场景

- 从平面图或零开始设计住宅并在 3D 中查看效果
- 让 AI 对话式完成画墙、布置与渲染
- 装修前估算油漆、瓷砖、砖块等建材用量
- 按建筑规范核查房间采光与无障碍设计

## 场景标签

 · 领域:家装/建筑设计与 CAD 工具

## 证据(README 行号)

> L18: Open the editor, connect the AI you already use (Claude, ChatGPT, Gemini, Cursor, Codex
> L142: The editor has a Model Context Protocol server inside:
> L236: No AI app? The editor has an assistant of its own, in the panel that opens with it (the

## 星数曲线

```mermaid
xychart-beta
    title "3dneweraai/3d-new-era-ai 星数(近 19 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 297 --> 461
    line [310, 358, 379, 383, 388, 394, 400, 404, 415, 419, 420, 421, 425, 428, 430, 434, 436, 438, 448]
```

2026-12-09 310 → 2026-12-30 448（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `73e07fb5c0b2` · [字段定义](../../DATASET.md)*
