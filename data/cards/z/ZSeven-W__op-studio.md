# ZSeven-W/op-studio

⭐ 7,913 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**面向设计师与开发者的 AI 原生矢量/原型/3D 编辑器**

由 Rust 与自研 Jian 渲染框架构建的开源编辑器，前身名为 OpenPencil，同一份 .op 文档可包含界面布局、交互原型、幻灯片与可逐部件编辑的 3D 场景。支持从草图/截图生成界面、按钮连接屏幕的预览流程、3D 建模与骨骼动画，导出 GLB、HTML、PPTX、PDF、视频等。内置 MCP 服务器与 op CLI，可接入 Claude Code、Codex、OpenCode、Copilot 等本地客户端或内置 API provider；桌面端提供 Homebrew/Scoop/直接下载安装，WebAssembly 版本可嵌入产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器与 op CLI，通过 HTTP MCP 控制桌面/浏览器/无头画布
- 支持 Figma .fig 导入与 react-tailwind 代码生成导出
- 3D 部件级编辑与 GLB 导出，每个可见部件保留名称、变换与材质
- 参考图驱动建模技能（image-to-3d）与 12 种材质精修

## 适用场景

- 从草图或截图生成可编辑的界面并继续手动调整
- 制作可点击原型并导出 HTML/PPTX 演示
- 在编辑器中逐部件建模 3D 资产并导出 GLB
- 通过 MCP 让 agent 批量生成与修改设计页面

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  Design interfaces, prototype interactions and build 3D models you can edit part by part.
> L150: Choose a provider in **Agent Settings**. The desktop app can also connect to local clients such as Claude Code, Co
> L158: The CLI drives OP Studio through HTTP MCP. Use `op start` to control the desktop canvas, `op start --web` for the 

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/op-studio 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7677 --> 7934
    line [7698, 7815, 7861, 7913]
```

2026-12-21 7,698 → 2026-12-24 7,913（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4bfa2f87f225` · [字段定义](../../DATASET.md)*
