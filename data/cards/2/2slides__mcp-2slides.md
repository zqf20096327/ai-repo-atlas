# 2slides/mcp-2slides

⭐ 35 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/2slides/mcp-2slides) · [官网](https://2slides.com) · 组织维护

**面向 MCP 客户端的 2slides 幻灯片生成服务接入包**

将 2slides.com 的幻灯片工具通过 MCP 协议暴露给 AI agent：提供 10 个工具，覆盖预置主题 PowerPoint 生成、按参考图或自由描述生成定制幻灯片（Nano Banana）、AI 语音旁白、ZIP 导出（页面图 + 音频 + 文本），以及检索 20,000+ 真实发布演示文稿的幻灯片结构参考（Slide References，需 Pro 订阅）。支持托管 Streamable HTTP 端点与本地 stdio 两种接入方式，需从 2slides.com 获取 API key，按页计费（credits）。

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

- 通过 MCP 暴露 10 个工具：主题 PPT、参考图风格幻灯片、语音旁白、ZIP 导出、结构参考检索
- 支持 Streamable HTTP 托管端点与 stdio 本地包两种接入方式
- 支持 20 余种输出语言，单/双讲解人共 30 种语音
- Slide References 提供 500+ 发布文稿的页面级布局规格（元素坐标、字号、配色）

## 适用场景

- 在 Claude Code 或 Claude Desktop 中对话生成 PPT 与定制幻灯片
- 为已生成的幻灯片批量添加 AI 语音旁白并导出音频文件
- 检索真实财报/投资者日演示文稿的结构与版式作为制作参考

## 场景标签

`AI 写作` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Expose 2slides.com tools to MCP clients: generate PowerPoint decks
> L15: 2slides runs a hosted **Streamable HTTP** MCP endpoint, and also ships this **stdio**

## 星数曲线

```mermaid
xychart-beta
    title "2slides/mcp-2slides 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-13 34 → 2026-12-12 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `30e93910253e` · [字段定义](../../DATASET.md)*
