# byteuser1977/ColaMD-themes

⭐ 105 · CSS · MIT · 推送 2026-12-19 · [GitHub](https://github.com/byteuser1977/ColaMD-themes) · [官网](https://colamd-themes.traesite.cn/) · 个人维护 · 中文 README

**给 ColaMD 用户的 69 套 Markdown 主题与多格式导出工具包**

面向 ColaMD（Agent 原生 Markdown 编辑器）的主题开发与导出工具包：可从网页、本地 HTML、Word 文档、PDF（可选含 PPT 版式）提取视觉样式生成 CSS 主题文件，经对比度与设计约束校验后，用于将 Markdown 导出为 HTML、A4 PDF、16:9 幻灯片 PDF、DOCX 与 PPTX。以全局 CLI（cthemes）提供，也可作为 DSH 插件安装供 agent 调用；需 Node/npm 环境，PDF 导出经 Puppeteer(Chromium) 渲染。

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

- 69 套 CSS 主题 + 15 种幻灯片版式，导出 HTML/PDF/DOCX/PPTX
- 从 URL/本地 HTML/DOCX/PDF 自动检测并提取主题
- WCAG 2.1 对比度计算与 15+ 设计约束规则校验
- 可作为 DSH 插件供 agent 生成、校验与导出主题

## 适用场景

- 把 Markdown 报告一键导出为带主题样式的 A4 PDF
- 从现有网页或 Word 文档提取视觉风格生成新主题
- 将长文档转换为 16:9 幻灯片 PDF 用于演示
- 让 agent 通过 DSH 插件自动生成并校验主题

## 场景标签

 · 领域:文档/办公工具

## 证据(README 行号)

> L14: > **69 themes** · Markdown → **HTML · A4 PDF · 16:9 slide PDF · DOCX · PPTX** · works as a DSH plugin or a CLI
> L16: A theme development & export toolkit for ColaMD — the Agent-native Markdown editor. Extract visual formatting from 
> L35: Or install it as a DSH plugin so agents can generate, validate and export themes in place:

## 星数曲线

```mermaid
xychart-beta
    title "byteuser1977/ColaMD-themes 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-22"]
    y-axis "stars" 46 --> 110
    line [51, 81, 101, 105, 105]
```

2026-12-10 51 → 2026-12-22 105（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `5df963ae5556` · [字段定义](../../DATASET.md)*
