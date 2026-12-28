# fabricioctelles/astro-webmcp

⭐ 21 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fabricioctelles/astro-webmcp) · [官网](https://www.npmjs.com/package/astro-webmcp) · 个人维护

**给 Astro 站点一行代码接入 WebMCP 供 AI agent 调用**

一个 Astro 集成插件，构建时从站点 HTML 提取标题与描述生成 /_webmcp/manifest.json 静态清单，客户端脚本在浏览器中基于 document.modelContext/navigator.modelContext 注册 4 个内置工具（搜索内容、列出章节、页面导航、读取页面元数据），并支持 JSON Schema 自定义工具、工具注解（readOnlyHint/untrustedContentHint/consequentialHint）、AbortSignal 取消与输出消毒。面向 Astro 站点开发者，使 AI agent 能结构化地发现和操作站点内容，而非让 agent 逐元素视觉解析页面。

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

- 自动生成静态 manifest.json，兼容 SSG 与 SSR，可 CDN 缓存
- 内置 4 个工具并支持 JSON Schema 自定义工具
- 三种搜索后端（manifest/pagefind/orama）并自动回退
- 输出消毒选项与跨来源 exposedTo 访问控制

## 适用场景

- 让 AI agent 直接搜索和导航我的 Astro 博客内容
- 为文档站声明结构化工具替代纯视觉解析
- 为站点表单补充 Declarative API 工具声明

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Astro integration that automatically exposes your site's content via WebMCP — allowing AI agents to discover, searc
> L16: WebMCP is a proposed web standard by Chrome that lets websites declare structured "tools" for AI agents. Instead of
> L33: npm install astro-webmcp

## 星数曲线

```mermaid
xychart-beta
    title "fabricioctelles/astro-webmcp 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-29 21 → 2026-12-28 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `007bbdd9594a` · [字段定义](../../DATASET.md)*
