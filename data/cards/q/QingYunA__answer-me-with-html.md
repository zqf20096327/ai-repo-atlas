# QingYunA/answer-me-with-html

⭐ 6,972 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/QingYunA/answer-me-with-html) · [官网](https://answer-me-with-html.com/) · 个人维护 · 中文 README

**让 AI Agent 用一页 HTML 回答复杂问题的技能**

一个 agent skill：用户提出问题后，agent 只写一份简短的 Markdown 草稿，随技能附带的 CLI 负责排版、主题与图表绘制，生成单文件 HTML 回答页，含时序图、状态图、对比表等。README 声称模型输出 token 约为直接手写 HTML 的 1/8。安装途径包括让 agent 自行安装、Claude Code 插件市场、DeepSeek Harness 插件、npx 或手动复制文件夹；需 Node.js 20+，无 npm install 步骤。支持常开模式、讲解视频生成（MP4 导出需 ffmpeg）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只写 Markdown 草稿，CLI 负责布局、配色与图表绘制（dagre 布局）
- 草稿出错时 CLI 返回行号与正确示例，agent 可一次修正
- 单文件 HTML 输出，无 CDN 链接，可离线打开与分享
- 支持 3b1b 风格讲解视频，浏览器内编码导出 WebM 无需 ffmpeg

## 适用场景

- 让 agent 用图表和表格解释技术概念（如 TCP 握手）
- 生成仓库模块结构、调用图的说明页
- 做多方案对比并给出带结论的决策页

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  An agent skill. Ask a hard question, get a page you can actually read instead of a wall of text. The model writes a
> L24: The agent writes a short Markdown draft and hands it to the CLI that ships with the skill. About 50 ms later you ha
> L178: So Answer me with HTML takes that work away from the model. The model writes content. The CLI handles layout, colo

## 星数曲线

```mermaid
xychart-beta
    title "QingYunA/answer-me-with-html 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6306 --> 7032
    line [6366, 6490, 6529, 6555, 6575, 6593, 6601, 6629, 6661, 6689, 6699, 6707, 6715, 6743, 6779, 6803, 6827, 6841, 6862, 6875, 6904, 6924, 6935, 6947, 6955, 6972]
```

2026-11-17 6,366 → 2026-12-16 6,972（+606）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6da2173d8ea7` · [字段定义](../../DATASET.md)*
