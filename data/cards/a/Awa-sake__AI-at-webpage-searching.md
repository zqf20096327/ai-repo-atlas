# Awa-sake/AI-at-webpage-searching

⭐ 7 · Python · 推送 2026-12-23 · [GitHub](https://github.com/Awa-sake/AI-at-webpage-searching) · 个人维护 · 中文 README

**给大学生用的 Edge 网页答题悬浮窗扩展**

面向高校学习场景的 Edge/Chromium 扩展（Manifest V3）：网页上选中文字、框选截屏或粘贴图片后，调用用户自配的 LLM API 在悬浮面板中流式生成解答。本地内置 KaTeX 渲染公式与化学式、highlight.js 做代码高亮；支持专家模式五段式精讲、自定义背景图、同题缓存与版本更新自检。无后端服务，安装后填自己的 API Key 即可直连使用；不支持商店页与 edge:// 页面注入，图片题需要视觉模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种取题方式：选区/整页/框选截屏/粘贴图片，多模态走视觉模型
- 本地打包 KaTeX+mhchem 渲染公式与化学方程式，highlight.js 高亮 30+ 语言
- 专家模式按考点解析→知识点→解答→易错点→延伸五段标签输出
- 支持 OpenAI 兼容端点直连或本地 Python 中继转发

## 适用场景

- 在网页刷题时框选题目直接生成分步解答
- 遇到公式混排或图片题交给视觉模型作答
- 想自定义解题深度时开启专家模式精讲

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Edge / Chromium 扩展（Manifest V3）。在网页上选中或框选一道题，面板里流式生成解答：
> L6: 发布版走公网直连——装好填自己的 API Key 就能用，不需要部署任何服务。
> L50: 任何 OpenAI 兼容端点都能接。

## 星数曲线

```mermaid
xychart-beta
    title "Awa-sake/AI-at-webpage-searching 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-24"]
    y-axis "stars" 6 --> 9
    line [8, 7, 7]
```

2026-12-14 8 → 2026-12-24 7（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e1dd8e09f501` · [字段定义](../../DATASET.md)*
