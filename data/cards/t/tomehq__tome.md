# tomehq/tome

⭐ 380 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tomehq/tome) · [官网](https://tome.center) · 组织维护

**开发者的开源文档平台：写 Markdown 生成文档站**

面向开发者的开源文档平台：用 Markdown/MDX 写作并构建为静态文档站，可自托管或部署到 Tome Cloud。功能包括 OpenAPI 自动生成 API 参考与交互式 playground、Pagefind/Algolia 搜索、多版本与多语言、GitHub Actions 自动部署、从 GitBook/Mintlify 一键迁移。AI 相关为可选功能：在 `tome dev` 或自建服务器上用用户自己的 OpenAI/Anthropic key 流式问答并附引用，另提供 MCP server 输出机器可读内容。MIT 许可，通过 npm 脚手架创建项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown/MDX 写作，构建为可部署任意位置的静态站点
- 从 OpenAPI 规范自动生成带交互 playground 的 API 参考
- AI chat 使用用户自备的 OpenAI/Anthropic key 流式输出带引用
- 提供 MCP server，为 AI 工具输出机器可读内容

## 适用场景

- 为开源项目搭建自托管文档站
- 从 OpenAPI 规范生成 API 参考文档
- 从 GitBook/Mintlify 迁移现有文档
- 在文档站中接入基于自有 API key 的问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6: Tome is an open-source documentation platform for developers. Write Markdown, get a beautiful docs site. Self-host f
> L39: - **AI chat** — Stream answers with citations using your OpenAI or Anthropic key in `tome dev` or on your own serve
> L40: - **MCP server** — Machine-readable output for AI tools

## 星数曲线

```mermaid
xychart-beta
    title "tomehq/tome 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 379 --> 381
    line [380, 380]
```

2026-12-02 380 → 2026-12-31 380（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0924f677833e` · [字段定义](../../DATASET.md)*
