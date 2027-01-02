# anything-that-has-blood/blooddesign

⭐ 6 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/anything-that-has-blood/blooddesign) · [官网](https://anything-that-has-blood.github.io/blooddesign/) · 组织维护

**自托管设计工具：人与 AI 模型在同一画布协作**

blooddesign 是一个自托管的设计编辑器，用户与任意 AI 模型在同一画布上工作：agent 绘制的图层与手绘图层相同，可手动移动图层、改色、编辑布局。提供图层/自动布局/组件与设计系统/原型播放/对比度检查等编辑能力，通过 MCP 让 Claude Code、Codex、Cursor 等编码 agent 读取、绘制和检查设计，支持导入 Figma、导出代码/图片/PPT，设计以文本文件文件夹形式存于 Git。提供 macOS/Linux/WSL 单程序、服务器容器部署与官方托管版 Designyard。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 接入 Claude Code、Codex、Cursor 等编码 agent，无需 key
- 支持 Anthropic、OpenAI、Gemini、Mistral、OpenRouter 及本地模型
- 支持从 Figma/网页/代码导入，导出 HTML、React、Godot 场景、PNG/PDF/SVG/PPT
- 设计以文本文件形式存于 Git，可用分支、合并与 PR review

## 适用场景

- 让编码 agent 根据描述生成页面，再手动调整图层与布局
- 自托管团队设计工具，多人实时协作与版本比较
- 将设计导出为响应式 HTML 或带自有组件的 React 代码

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L7: A design tool where you and any AI model work on the same canvas. Ask for a page, then move a layer, change a colour
> L53: - **Your coding agent**: Claude Code, Codex and Cursor read, draw and check designs over MCP.
> L87: |`worker/`|Talks to models and takes pictures of designs|

## 星数曲线

```mermaid
xychart-beta
    title "anything-that-has-blood/blooddesign 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6d0512ffe53f` · [字段定义](../../DATASET.md)*
