# Shaitrish/rupok

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Shaitrish/rupok) · [官网](https://rupok.app) · 个人维护 · 中文 README

**面向教师的开源智能白板，内置自有 AI 与 MCP 桥接**

用 Rust+wgpu+SolidJS 构建的白板软件，供教师在教室智能板和在线课堂使用，可作为 Note3 等付费白板应用的免费替代。核心机制：手写内容可被 AI 处理（求解、转公式、重绘、生成图表），魔法笔逐笔绘制图形；教师用自己的 API key 接入多家模型服务，或通过内置 MCP 桥让 Claude Code/Codex 等 agent 生成 Smart Object 互动课件。当前为 early alpha (v0.2.13)，桌面应用未签名，自托管 Docker 尚在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 选区 AI 菜单：Solve this / 转数学 / 修复草图 / 可视化等操作
- 魔法笔逐笔绘制图形，Smart Ink 手绘图形自动规整
- GPU 墨水引擎，支持压感、防误触与逐笔回放
- 通过 MCP 服务器让外部 AI agent 生成与操作课件

## 适用场景

- 在教室智能板或数位板上授课并手写板书
- 让 AI 把手写算式求解过程逐行写在白板上
- 让 Claude Code 等 agent 按课题生成互动课件
- 为缺席学生提供逐笔回放的课堂记录

## 场景标签

 · 领域:教育科技/教学工具

## 证据(README 行号)

> L4: An open-source smartboard and online-class board for teachers. Other boards save what you write; Rupok understands i
> L87: |✅|Magic pen and the AI menu with any AI: Claude, ChatGPT, Gemini, Grok, OpenRouter, Groq, DeepSeek, Mistral or a l
> L98: The magic pen, Solve this and the AI button use your own key for any AI:

## 星数曲线

```mermaid
xychart-beta
    title "Shaitrish/rupok 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `14c7986d4edd` · [字段定义](../../DATASET.md)*
