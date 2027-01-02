# byteuser1977/ColaMD-themes

⭐ 14 · CSS · MIT · 推送 2026-12-31 · [GitHub](https://github.com/byteuser1977/ColaMD-themes) · [官网](https://colamd-themes.traesite.cn/) · 个人维护 · 中文 README

**为 ColaMD 用户提供 69 套 Markdown 主题并导出 PDF/HTML/DOCX/PPTX**

面向 ColaMD（Agent 原生 Markdown 编辑器）的主题开发与导出工具包，提供 69 套 CSS 主题与 15 种幻灯片版式。可从网页、Word 文档、PDF、本地 HTML 中提取视觉样式生成主题，经 DESIGN.md 管道校验后导出为 HTML、A4 PDF、16:9 幻灯片 PDF、DOCX 与 PPTX。既可作 CLI 全局安装使用，也可作为 DSH 插件供 agent 调用生成、校验与导出主题；DESIGN.md 格式可被 Claude Code/Cursor/Windsurf 等 AI 编码工具读取。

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

- 69 套 CSS 主题（57 contract + 12 内置）与 15 种幻灯片版式
- 从 URL/HTML/DOCX/PDF 提取样式生成主题，支持 PPT 风格 token
- DESIGN.md 双向转换：CSS→DESIGN.md→CSS 无损往返并校验
- Markdown→幻灯片 Markdown→16:9 PDF 的一站式导出与内容检查

## 适用场景

- 为 Markdown 文档套用主题后导出成 PDF 报告或幻灯片
- 从现有网页或 Word 文档提取风格生成新主题
- 让 AI 编码 agent 通过 DESIGN.md 读取或生成设计规范

## 场景标签

 · 领域:文档工具/Markdown 渲染导出

## 证据(README 行号)

> L14: > **69 themes** · Markdown → **HTML · A4 PDF · 16:9 slide PDF · DOCX · PPTX** · works as a DSH plugin or a CLI
> L16: A theme development & export toolkit for ColaMD — the Agent-native Markdown editor. Extract visual formatting from 
> L35: Or install it as a DSH plugin so agents can generate, validate and export themes in place:

## 星数曲线

```mermaid
xychart-beta
    title "byteuser1977/ColaMD-themes 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-24", "2027-01-02"]
    y-axis "stars" 5 --> 114
    line [51, 81, 101, 105, 14, 14]
```

2026-12-10 51 → 2027-01-02 14（-37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `44eb101ff7b2` · [字段定义](../../DATASET.md)*
