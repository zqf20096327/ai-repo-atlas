# ZSeven-W/op-studio

⭐ 7,815 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ZSeven-W/op-studio) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**AI 原生设计编辑器：生成矢量设计、原型与可编辑 3D 场景**

以 Rust 编写的开源设计编辑器（前身为 OpenPencil），支持自然语言生成画布 UI、并发 Agent 团队并行绘制页面分区、视觉参考生图与图像转 3D，场景保存于 JSON 格式的 .op 文件并可导出 GLB。内置 MCP 服务器供 Claude Code/Codex/OpenCode 等 CLI 代理读写 .op 文件；提供 9+ 内置模型供应商预设与按模型能力分级的提示词适配。多平台导出 React/Vue/Flutter 等 9 种代码格式，支持 Web、桌面与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 Prompt 直接在无限画布生成并流式渲染 UI
- 并发 Agent 团队：编排器拆分页面分区并行生成
- 内置 MCP 服务器（stdio + HTTP），一键接入多家 CLI 代理
- .op 为 JSON 设计即代码，导出 9 种前端代码格式与 GLB

## 适用场景

- 用自然语言快速生成和迭代 UI 设计稿
- 把设计文件导出为 React/Vue/Flutter 等代码
- 为游戏或 3D 工具创建可编辑 3D 场景并导出 GLB
- 在终端通过 MCP 代理读写和修改设计文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7:  AI-native design for vectors, prototypes and editable 3D scenes.
> L248: - **Text-to-design** — describe a page, get it generated on canvas in real-time with SSE streaming animation

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/op-studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 7687 --> 7826
    line [7698, 7815]
```

2026-12-21 7,698 → 2026-12-22 7,815（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0847e52c4b14` · [字段定义](../../DATASET.md)*
