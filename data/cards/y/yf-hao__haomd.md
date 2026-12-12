# yf-hao/haomd

⭐ 55 · TypeScript · 推送 2026-11-15 · [GitHub](https://github.com/yf-hao/haomd) · 个人维护 · 中文 README

**面向写作者的跨平台 AI Markdown 编辑器**

基于 Tauri 2 + React + TypeScript 构建的跨平台 Markdown 编辑器，核心为 CodeMirror 6 编辑器，支持大文件编辑、多标签页、实时预览、自动保存与大纲导航。AI 部分作为可选功能：支持 Dify 与 OpenAI 兼容 API 提供商，提供文档对话、选区问答、图片视觉理解、全局记忆与对话压缩，需在设置中配置 API Key。另支持 KaTeX/Mermaid/思维导图渲染、音视频嵌入、浏览器版工作区，可导出 PDF/HTML/Word。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 CodeMirror 6，支持大文件（>10MB）编辑与多标签页
- AI 助手支持 Dify（默认）与 OpenAI 兼容 API，含文档对话、选区问答、视觉理解、全局记忆
- KaTeX、Mermaid、思维导图渲染及 PDF/HTML/Word 导出
- 音频、视频、图片可直接嵌入 Markdown 播放/显示

## 适用场景

- 需要 AI 辅助问答和摘要的 Markdown 文档写作
- 撰写含数学公式、流程图、思维导图的技术文档
- 在编辑器内直接阅读 PDF 并做选词翻译
- 导出为 PDF/HTML/Word 分享文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L4: 高性能、跨平台的 Markdown 编辑器，基于 Tauri 2 + React + TypeScript 构建。具备实时预览、AI 助手集成、可视化图表、多标签页编辑和离线优先体验。
> L118: HaoMD 支持多种 AI 提供商，可在应用内配置：
> L134: > **注意**：使用 AI 功能需要在 设置 > AI 设置 中配置相应的 API Key。

## 星数曲线

```mermaid
xychart-beta
    title "yf-hao/haomd 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-11-13 55 → 2026-12-12 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bbc18131cf2a` · [字段定义](../../DATASET.md)*
