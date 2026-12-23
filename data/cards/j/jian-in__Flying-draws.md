# jian-in/Flying-draws

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jian-in/Flying-draws) · 个人维护 · 中文 README

**给开发者用画布圈选批注驱动 Agent 改代码的本地桌面工作台**

基于 Electron 与 Excalidraw 的本地桌面画布，两种用法：内置 Fuxi 内核的 Agent 接收截图与圈选像素坐标后改项目代码，每轮结果截图按 v1→v2 排列并记录文件差异；或通过 MCP 桥接接入 Claude Code、Codex、Cursor 等客户端，提供 canvas_read/canvas_draw/canvas_propose 等 10 个画布工具。附加讲题、手写批改、FSRS 复习、PDF 题目导入等学习功能。数据全部存本机，仅在发起任务时把画板描述与截图发给自配的模型服务商。目前只在 Windows x64 测过，接入外部 Agent 需本机 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 截图圈选换算原图像素坐标发给 Agent，结果图并排比对并按轮次排列
- MCP 桥接提供 10 个画布工具，canvas_propose 生成待确认的虚线提议
- 讲题/批改/自测/FSRS 复习与 PDF 导入，全部本机渲染
- 支持 OpenAI 兼容、Anthropic Messages、Gemini 三种模型协议

## 适用场景

- 在画布上圈出页面截图位置让 Agent 改代码并逐轮迭代
- 多个 Agent 通过 MCP 在同一画板上协作绘制架构图
- 导入 PDF 题目让 Agent 讲解、批改手写推导并安排复习

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Flying draws 是一个本地桌面画布，基于 Electron 和 Excalidraw，中文手写字体随包带着，断网也能画。它有两种用法：
> L13: - **给别的 Agent 当画布**：通过 MCP 接入 Claude Code、Codex、Cursor、Antigravity 等客户端。Agent 能读懂你画的框、线和圈，也能把它的想法先画成提议，等你确认。
> L94: 到 Releases 下载 `Flying-draws-win32-x64.zip`，解压到任意目录，运行里面的 `Flying draws.exe`。包里已带 Electron 和 Fuxi 内核，不用装 Node.js。

## 星数曲线

```mermaid
xychart-beta
    title "jian-in/Flying-draws 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `7b433fb5502f` · [字段定义](../../DATASET.md)*
