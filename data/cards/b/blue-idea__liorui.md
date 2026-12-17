# blue-idea/liorui

⭐ 126 · Shell · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/blue-idea/liorui) · [官网](https://blueecho-six.vercel.app/products/liorui) · 个人维护

**面向开发者的本地优先桌面 AI UI 原型生成器**

跨平台桌面应用，将自然语言提示、截图或设计参考转换为可运行、可编辑的 React / Next.js / Expo 项目，项目文件、SQLite 状态、预览与 Git 快照均保留在本地。生成前先通过结构化问题产出设计蓝图供审批；生成后支持点击元素定位到组件文件行范围做局部编辑，并自动运行 TypeScript 诊断与构建校验进行修复循环。模型通过自带 API key 使用 OpenAI、DeepSeek、本地 Ollama 或任意 OpenAI 兼容端点。源码当前未公开，计划在达到 2k stars 后发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提示词/截图生成可运行 React / Next.js / Expo 项目
- 点击元素定位源码行范围的局部编辑（Local Edit）
- 本地 Ollama 与 OpenAI 兼容端点等 BYOK 模型配置
- 每次 AI 迭代自动创建本地 Git 快照，可回滚

## 适用场景

- 在本地把产品想法快速变成可运行的前端原型
- 对生成的原型逐元素调整样式与交互
- 用自有模型 key 生成移动端 Expo 原型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: > **Code builds everything.** LiorUI is a local-first **AI UI generator** that turns a prompt, a screenshot or a des
> L172: |**Local-First Workspace**|Project files, SQLite app state, chat history, previews, and version snapshots stay on 
> L174: |**Custom Models & Providers**|Supports OpenAI, DeepSeek, local Ollama, and any OpenAI-compatible endpoint with in

## 星数曲线

```mermaid
xychart-beta
    title "blue-idea/liorui 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 138
    line [4, 9, 13, 14, 17, 20, 64, 118, 113, 117, 122, 123, 126]
```

2026-12-02 4 → 2026-12-17 126（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c1fb9034c565` · [字段定义](../../DATASET.md)*
