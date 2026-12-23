# ZSeven-W/op-studio

⭐ 7,861 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**面向设计师的 AI 原生矢量/原型/3D 编辑器**

由 Rust 与自研 Jian 渲染框架构建的开源编辑器，原名为 OpenPencil，同一文档可同时容纳界面布局、屏幕跳转、幻灯片与可逐部件编辑的 3D 场景。支持草图/截图生成界面、可点击原型预览、骨骼动画时间轴、Figma 导入与 React-Tailwind 代码导出。内置 MCP 服务器与 `op` CLI，可通过 Claude Code、Codex、OpenCode、Copilot 等本地客户端驱动编辑器，提供 GLB/HTML/PDF/PPTX/视频等多种导出。桌面版支持 Homebrew、Scoop 与 GitHub Releases 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器与 `op` CLI，agent 可通过 HTTP MCP 或 stdio 驱动编辑器
- 可编辑 3D 场景：六种实体类型、材质/光照/骨骼动画，导出带命名网格节点的 GLB
- 导入 Figma `.fig`、HTML、浏览器快照，导出 React-Tailwind 源码
- 图像转 3D 技能引导 agent 从参考图生成可编辑几何体

## 适用场景

- 从草图或截图生成界面并继续手动编辑图层与组件
- 制作可逐部件编辑并导出 GLB 的 3D 资产
- 为 agent 团队提供 MCP 工具来自动化设计与建模流程
- 将编辑器以查看器 SDK 形式嵌入自己的产品

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L25: **OP Studio is the new name for OpenPencil.** Your existing `.op` files still open. A document can hold interface l
> L148: ## AI-Native Design
> L158: The CLI drives OP Studio through HTTP MCP. Use `op start` to control the desktop canvas, `op start --web` for the 

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/op-studio 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7682 --> 7877
    line [7698, 7815, 7861]
```

2026-12-21 7,698 → 2026-12-23 7,861（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `bb073b646810` · [字段定义](../../DATASET.md)*
