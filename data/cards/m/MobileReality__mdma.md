# MobileReality/mdma

⭐ 77 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MobileReality/mdma) · 组织维护

**扩展 Markdown 的交互式文档规范：让 LLM 输出表单/审批等组件**

MDMA 在 Markdown 中用 fenced mdma 代码块定义交互组件（表单、按钮、表格、图表、审批门、Webhook 等 10 种），使 LLM 以带 schema 的结构化组件而非纯文本回应，前端用配套 React 渲染包即时渲染并可用 validate() 校验。提供 parser/runtime/spec/prompt-pack/render-react 等 npm 包；prompt-pack 含按模型定制的 AUTHOR/FIXER 提示变体与评测矩阵，外部数据源机制让模型只写 {source, params} 而非数据行。发布于 @mobile-reality npm org。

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

- 10 种内置交互组件由 @mobile-reality/mdma-renderer-react 开箱渲染
- AUTHOR/FIXER 提示变体按模型定制，附各模型评测通过率矩阵
- 外部数据源机制：模型只写 {source, params}，数据由宿主注册提供
- 内置 validate() 与 fixer 自动修复失败的 LLM 输出

## 适用场景

- 在 AI 对话中内联呈现表单、审批门等可操作组件
- 为自有应用渲染 LLM 生成的结构化交互文档
- 按评测矩阵为产品选择适配 MDMA 规范的模型

## 场景标签

 · 领域:LLM 基础设施/交互式 UI

## 证据(README 行号)

> L27: MDMA extends Markdown with interactive components defined in fenced `mdma` code blocks. A regular Markdown file bec
> L203: 10 built-in component types, all rendered out of the box by `@mobile-reality/mdma-renderer-react`:
> L242: All packages are published under the `@mobile-reality` npm org.

## 星数曲线

```mermaid
xychart-beta
    title "MobileReality/mdma 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-12-03 77 → 2027-01-01 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7a70a39a10bc` · [字段定义](../../DATASET.md)*
