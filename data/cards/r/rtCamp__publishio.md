# rtCamp/publishio

⭐ 14 · PHP · GPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rtCamp/publishio) · [官网](https://wordpress.org/plugins/publishio) · 组织维护

**给 WordPress 站点加 MCP 服务器，让 Claude/ChatGPT 按站点设计系统建页面**

一个 WordPress 插件，在自有站点上暴露自托管、带 OAuth 的 MCP 端点，使 ChatGPT、Claude 等 MCP 客户端可通过对话创建和编辑页面与文章。AI 优先复用站点已有的 block patterns 并以主题原生块样式写入，写入前先给出整页计划并等待确认，AI 不能直接发布，内容保持草稿。要求 WordPress 6.9+、PHP 8.2+、非 Plain 固定链接；仅支持符合 CIMD 的客户端，Cursor、Gemini CLI、Windsurf 暂无法连接，ACF 字段暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管 MCP 端点（wp-json/mcp/publishio），无第三方中转服务
- AI 从站点已有 block patterns 构建内容，保留主题的布局与排版
- 先出计划再写入、逐节修改且每次保存前校验，AI 无法直接发布
- 随插件附带 SKILL.md 内容指南，AI 助手可经 MCP 自动读取

## 适用场景

- 编辑团队用自然语言按品牌设计系统产出落地页和博客文章
- 让 ChatGPT/Claude 直接操作自己的 WordPress 站点建页
- 在不改动设计师成果的前提下批量生成营销活动页

## 场景标签

 · 领域:内容管理系统/发布工具

## 证据(README 行号)

> L9: **Publishio is AI publishing that follows your design system.** Connect ChatGPT, Claude, or any Model Context Protoc
> L11: Publishio is not another AI writer, and it is not a page builder that reinvents your layout. It is a native **MCP s
> L25: - **Connect ChatGPT, Claude, and other MCP clients:** A standard MCP server for WordPress that works with ChatGPT, 

## 星数曲线

```mermaid
xychart-beta
    title "rtCamp/publishio 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4da54c530fe3` · [字段定义](../../DATASET.md)*
