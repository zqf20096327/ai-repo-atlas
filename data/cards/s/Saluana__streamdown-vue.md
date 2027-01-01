# Saluana/streamdown-vue

⭐ 54 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Saluana/streamdown-vue) · 个人维护

**Vue 3/Nuxt 3 的流式 Markdown 渲染组件库**

提供 <StreamMarkdown> 组件与配套工具函数，在 Vue 3 与 Nuxt 3 中逐 token/逐块增量渲染 Markdown，并在流式过程中修复不完整标记（parseIncompleteMarkdown/parseBlocks）。功能覆盖 GFM 表格与任务列表、KaTeX 数学（按需加载）、Shiki 代码高亮（含复制/下载按钮与可扩展操作栏）、Mermaid 图表、URL 前缀白名单安全加固，以及组件覆盖层与 data-streamdown 数据属性便于样式定制与测试。支持 SSR 与快速水合，通过 npm/pnpm/yarn/bun 安装。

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

- 流式渲染中增量修复不完整 Markdown，避免闪烁与高亮丢失
- KaTeX 按需加载，无数学内容不下载约 250 KB JS
- 基于 allow-list 的链接/图片 URL 加固（拦截 javascript: 等）
- 组件覆盖层与 data-streamdown 属性支持样式定制与测试

## 适用场景

- AI 聊天应用中逐 token 流式渲染 LLM 回复
- Nuxt SSR 页面中渲染含数学公式与代码块的 Markdown
- 需要自定义代码块按钮或标签渲染的 Markdown 界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: `streamdown-vue` brings Streamdown-style streaming Markdown to Vue 3 & Nuxt 3. It ships a `<StreamMarkdown>` compone
> L178: ## 5. Deep Dive Tutorial – Live Streaming (AI / SSE)
> L213: Why repair first? Without repair, a trailing `**` or lone ``` will invalidate the final tree and cause flicker or 

## 星数曲线

```mermaid
xychart-beta
    title "Saluana/streamdown-vue 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-01"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-03 53 → 2027-01-01 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d3b25d581ec0` · [字段定义](../../DATASET.md)*
