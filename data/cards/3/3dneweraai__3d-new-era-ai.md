# 3dneweraai/3d-new-era-ai

⭐ 379 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/3dneweraai/3d-new-era-ai) · [官网](https://3dneweraai.github.io/3d-new-era-ai/) · 组织维护

**Rust 开源家装与户型编辑器，内置 MCP 服务器供 AI 智能体操作设计**

用 Rust 编写的开源住宅设计、户型与室内设计编辑器，提供桌面应用、浏览器编辑器（WebGPU/WebGL）与托管连接器三种使用方式。内置本地 MCP 服务器（127.0.0.1:7878），Claude、ChatGPT、Cursor 等 MCP 客户端可绘制墙体、布置家具、校验照明与人体工学并渲染照片，改动实时显示且可撤销。编辑器本身可独立使用；内置助手按积分计费，也可自带 API key 或接 Ollama 本地模型。支持打开 Sweet Home 3D 项目，导出切割清单 CSV/DXF。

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

- 内置 MCP 服务器，AI 客户端可实时编辑项目并渲染照片
- 参数化柜体与 cut_list 导出 CSV/DXF/SVG 切割清单
- 支持 Ollama 本地模型或自带 Anthropic/OpenAI/OpenRouter key
- 提供桌面应用、浏览器编辑器与托管连接器三种形态

## 适用场景

- 让 AI 智能体在本地把扫描户型图转成可渲染的 3D 设计
- 家装设计时生成壁纸、瓷砖、油漆等物料用量清单
- 在浏览器里不装软件直接编辑户型并接入自己的 AI 客户端

## 场景标签

 · 领域:建筑设计/家装工具

## 证据(README 行号)

> L11: An open-source **home design, floor plan and interior design editor** written in Rust,
> L12: built so that **your AI can design with you**. It ships with a
> L102: **With the desktop app.** The editor serves MCP at `http://127.0.0.1:7878/mcp` while it is

## 星数曲线

```mermaid
xychart-beta
    title "3dneweraai/3d-new-era-ai 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 304 --> 385
    line [310, 358, 379]
```

2026-12-09 310 → 2026-12-12 379（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ad8bd2f6c939` · [字段定义](../../DATASET.md)*
