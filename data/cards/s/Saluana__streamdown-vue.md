# Saluana/streamdown-vue

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-11-15 · [GitHub](https://github.com/Saluana/streamdown-vue) · 个人维护

**Vue 3/Nuxt 3 的流式 Markdown 渲染组件，适配 LLM 逐 token 输出**

提供 `<StreamMarkdown>` 组件，将到达中的 Markdown 增量渲染（逐 token/逐 chunk），内置不完整 Markdown 修复（parseIncompleteMarkdown）与分块解析（parseBlocks），支持 GFM 表格、KaTeX 数学（按需加载）、Shiki 语法高亮、Mermaid 图、链接/图片 URL 白名单加固、组件覆盖层与 data-streamdown 样式钩子。面向 Vue 3 / Nuxt 3 开发者，配套 SSE 流式示例教程。需自行安装 peer 依赖 vue；KaTeX 不再捆绑，含数学内容时需 preloadMath() 预加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式过程中的不完整 Markdown 修复，保持中间渲染稳定
- GFM/KaTeX/Shiki/Mermaid 渲染支持，KaTeX 按需加载
- 链接与图片 URL 的 allow-list 安全加固（拦截 javascript: 等）
- data-streamdown 属性标记与组件覆盖层，便于定制样式与测试

## 适用场景

- 为 AI 聊天界面渲染逐 token 到达的 LLM Markdown 回复
- SSE 流式接口输出的实时 Markdown 展示
- 需要数学公式、代码高亮、Mermaid 图的流式内容页面

## 场景标签

 · 领域:前端组件/AI 应用 UI

## 证据(README 行号)

> L3: `streamdown-vue` brings Streamdown-style streaming Markdown to Vue 3 & Nuxt 3. It ships a `<StreamMarkdown>` compone
> L178: ## 5. Deep Dive Tutorial – Live Streaming (AI / SSE)

## 星数曲线

```mermaid
xychart-beta
    title "Saluana/streamdown-vue 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-11-11 53 → 2026-12-10 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `08a33532ff24` · [字段定义](../../DATASET.md)*
