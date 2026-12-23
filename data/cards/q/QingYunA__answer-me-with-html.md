# QingYunA/answer-me-with-html

⭐ 7,072 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/QingYunA/answer-me-with-html) · [官网](https://answer-me-with-html.com/) · 个人维护 · 中文 README

**让 AI Agent 用一页可读 HTML 回答复杂问题的技能**

一个 agent skill 与随附 CLI：用户照常提问，agent 只写一份简短 Markdown 草稿，CLI 负责模板选择、面板排版、主题、SVG 图形绘制，生成单文件离线可开的 HTML 页面（含序列图、流程图、对比表等）。作者给出 token 对比数据：模型只需写手写 HTML 约 1/8 的量。支持 Claude Code、Codex、Cursor、OpenCode 等多种 agent 宿主，提供插件、npx 与手动复制三种安装方式，并含讲解视频生成、always-on 模式与斜杠命令设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只写 Markdown 草稿，CLI 负责布局、配色与图形绘制
- 生成单文件 HTML 页面，无 CDN 依赖，可离线打开
- 草稿出错时 CLI 返回行号与正确示例供 agent 修正
- 支持讲解视频生成（浏览器内编码，可选 ffmpeg 导出 MP4）

## 适用场景

- 让 agent 解释 TCP 握手这类多步骤概念时得到带图示的页面
- 让 agent 分析代码仓库的模块结构并生成调用图
- 做多方案对比时得到带 ✓/✗ 表格的结论页
- 生成 3Blue1Brown 风格的讲解小视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  An agent skill. Ask a hard question, get a page you can actually read instead of a wall of text. The model writes a
> L24: The agent writes a short Markdown draft and hands it to the CLI that ships with the skill. About 50 ms later you ha
> L178: So Answer me with HTML takes that work away from the model. The model writes content. The CLI handles layout, colo

## 星数曲线

```mermaid
xychart-beta
    title "QingYunA/answer-me-with-html 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6554 --> 7119
    line [6601, 6629, 6661, 6689, 6699, 6707, 6715, 6743, 6779, 6803, 6827, 6841, 6862, 6875, 6904, 6924, 6935, 6947, 6955, 6972, 6985, 7009, 7026, 7040, 7052, 7065, 7072]
```

2026-11-24 6,601 → 2026-12-23 7,072（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b439eb2110e8` · [字段定义](../../DATASET.md)*
