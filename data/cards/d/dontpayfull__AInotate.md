# dontpayfull/AInotate

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/dontpayfull/AInotate) · [官网](https://www.dontpayfull.com/labs/ainotate/) · 组织维护

**为 AI agent 提供截图标注的 MCP 服务器与 CLI 工具**

从网页、窗口或已有截图定位目标元素，自动绘制编号步骤、箭头、方框、标签，并把标签放置在空白处以避免遮挡内容；网页截图时自动扫描并涂黑邮箱、令牌、卡号等敏感信息，不使用可逆的模糊遮挡。以 MCP 服务器、CLI 与 Python API 三种形式提供，本地运行、除加载目标页面外不发起网络请求。macOS 功能标记 verified，Windows/Linux 为 experimental。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器接入 Claude Code、Codex、Gemini CLI、Cursor 等 MCP 客户端
- 标签自动规划放置：每标签尝试数百个位置，箭头绕开文字
- solid redact 涂黑与自动隐私扫描（邮箱/电话/卡号/IBAN/API key/JWT）
- OCR 定位文字（Apple Vision/Windows OCR/Tesseract），macOS 经 Accessibility API 定位桌面控件

## 适用场景

- 让 agent 用带编号步骤的截图回答“这个按钮在哪”
- 生成带标注的 bug 报告和工单图片，敏感信息先涂黑
- 把分步截图合成 Markdown/HTML/PDF 操作指南
- 文档与 changelog 中生成指向 UI 元素的截图

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: MCP server
> L23: result before sending it. It works in Claude Code, Cowork, Claude Desktop,
> L24: Codex, Gemini CLI, Cursor and any other MCP client, and from the command

## 星数曲线

```mermaid
xychart-beta
    title "dontpayfull/AInotate 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 20
    line [10, 11, 12, 14, 15, 16, 19, 19]
```

2026-12-03 10 → 2027-01-01 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5d2623603d6d` · [字段定义](../../DATASET.md)*
