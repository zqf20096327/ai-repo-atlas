# ng-galien/maket

⭐ 21 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ng-galien/maket) · [官网](https://ng-galien.github.io/maket/) · 个人维护

**让 AI 助手以 HTML/CSS 生成海报、传单、标签等版式文档**

Maket 提供 MCP server 与桌面应用，为 Claude、Codex、Gemini 等 MCP 客户端提供带实时预览的 HTML/CSS 画布。支持品牌设计令牌、图片素材库、按 JSON Schema 类型化行批量渲染的集合（每行一页）、绑定校验状态与版本历史的活文档；经 headless Chromium 导出打印级 PDF，或生成 Gmail 草稿由用户审阅发送。提供 macOS/Windows/Linux 安装包（内置运行时，无需 Node.js），也提供 npm 方式部署 headless 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTML/CSS 画布按毫米定尺寸，AI 写入即实时预览
- JSON Schema 驱动的数据集合，每行渲染一页变体
- 带版本历史与修订校验的活文档，支持原生 HTML 控件编辑
- 三个内置 Agent 技能指导 AI 设计、套用品牌与审稿

## 适用场景

- 批量生成产品标签、活动徽章、个性化传单系列
- 用 AI 排版海报并导出打印级 PDF
- 维护随数据更新而同步的状态板、清单或报告文档
- 起草邮件文档并转交 Gmail 草稿自行审阅发送

## 场景标签

 · 领域:AI 应用/文档设计工具

## 证据(README 行号)

> L3: **Create visual documents with your AI assistant.** Maket gives Claude, Codex, Gemini, and other MCP clients an HTML
> L10: ng-galien/maket MCP server
> L23: Maket App is the default way to run Maket. It includes the interface, server,

## 星数曲线

```mermaid
xychart-beta
    title "ng-galien/maket 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `198c5547e61a` · [字段定义](../../DATASET.md)*
