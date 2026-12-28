# Razee4315/Paperling

⭐ 615 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Razee4315/Paperling) · [官网](https://razee4315.github.io/Paperling/) · 个人维护

**给想直接读写 Markdown 的人提供免配置编辑器与可选 AI 修订**

基于 Tauri、React 和 TypeScript 构建的 Markdown 阅读与编辑器，打开任意 .md 文件即可渲染阅读或分屏实时编辑，支持 KaTeX 数学、mhchem 化学式、Mermaid 图表渲染。提供 AI 侧边栏（Ask/Agent 模式），Agent 模式以行内 diff 提出编辑建议，用户逐条接受或拒绝；选中文本可改写、翻译等。面向只想打开文件即写、不需要 vault 和插件体系的用户。提供 Windows/macOS/Linux/Android 安装包及 Scoop、Nix 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分屏实时预览：KaTeX 数学、mhchem 化学、Mermaid 图表随输入渲染
- AI Agent 模式以行内 diff 提出编辑，用户接受或拒绝后才写入
- Bring your own model：兼容任意 OpenAI 兼容端点，API key 存于系统钥匙串
- 跨平台安装包覆盖 Windows（x64/arm64/便携版）、macOS、Linux、Android

## 适用场景

- 打开和编辑项目 README、文档、笔记而不想装重型应用
- 用 AI 对文档段落做改写、翻译、总结并逐条审核
- 写作时实时渲染数学公式、化学式和图表

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  A no-setup Markdown reader and editor. Open any <code>.md</code> file and read it beautifully, edit with live previ
> L100: - **Bring your own model** — works with any OpenAI-compatible endpoint: OpenAI, Google Gemini (OpenAI-compat), Oll
> L133: - **Native performance** — built with Tauri

## 星数曲线

```mermaid
xychart-beta
    title "Razee4315/Paperling 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 603 --> 616
    line [604, 605, 606, 609, 610, 611, 610, 611, 612, 613, 614, 615, 615]
```

2026-11-29 604 → 2026-12-28 615（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0a95c2c203c5` · [字段定义](../../DATASET.md)*
