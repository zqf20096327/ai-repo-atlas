# grafta-design/grafta

⭐ 3 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/grafta-design/grafta) · [官网](https://grafta.design) · 组织维护

**让 Claude/ChatGPT/Cursor 等 AI 直接读写 Figma 文件的 MCP 工具**

grafta 以 MCP 工具集形式接入用户已有的 AI 应用（Claude Desktop/Code、ChatGPT/Codex、OpenCode、Cursor、VS Code），让 AI 能读取 Figma 文件中的屏幕、颜色、变量与组件的精确数值，按自然语言修改设计，并按用户技术栈生成带精确尺寸、颜色与图标的前端代码。本地运行，无网络调用，无需 Figma 账号或 API key；另提供 macOS/Linux/Windows 程序与 Figma 桌面端面板以操作当前打开的文件。修改保存为新文件，不覆盖原文件；代码质量取决于所用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具集接入 Claude、ChatGPT、Cursor、OpenCode 等 AI 应用
- 本地运行、无网络调用、无需账号与 API key（MIT 许可）
- 覆盖 Figma Design、Slides、FigJam、Sites 四类文件
- AI 修改结果存为新文件，不覆盖原文件

## 适用场景

- 用自然语言询问设计文件中的屏幕、颜色与组件构成
- 让 AI 直接修改设计（改色、暗色模式、新增屏幕）
- 把 Figma 设计按团队技术栈转为代码
- 离线环境下读取与修改本地 Figma 文件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: **Talk to your Figma files through the AI you already use.** Ask Claude, ChatGPT, Cursor or OpenCode what's in a de
> L38: |**OpenCode**|`opencode mcp add grafta --global -- npx -y grafta mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "grafta-design/grafta 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `62cf9725ab46` · [字段定义](../../DATASET.md)*
