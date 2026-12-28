# STARDUSTLC666/dsh-ppt

⭐ 98 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/STARDUSTLC666/dsh-ppt) · [官网](https://github.com/STARDUSTLC666/dsh-suite) · 个人维护 · 中文 README

**DSH 插件：从大纲或旧稿生成可编辑 PPTX 与离线放映稿**

DeepSeek Harness（DSH）的演示文稿插件，需 DSH >=0.2.2-rc.3。将 Markdown 大纲、Word、Excel、PDF、保存的 HTML、LaTeX/Beamer 导入后生成演示文稿，提供 24 套主题、41 种版式，支持逐页修改、翻新已有 PPTX 并套用公司母版（提取配色、保存品牌元素到 brand-kit.json）。导出可编辑 PPTX、离线 HTML 放映稿（含提词台、激光笔、画笔）、Word 讲稿、Excel 数据与 Remotion 视频分镜。通过 13 个 ppt_* 工具在对话中调用，另提供 AI 预审、模拟答辩和视觉审查（按需开启）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入大纲/Word/Excel/PDF/HTML/LaTeX 生成演示文稿
- 24 套主题、41 种版式，含瀑布图、桑基图、甘特图等图表
- 翻新旧 PPTX：保留原配色或套用公司母版，保存品牌配置
- 导出可编辑 PPTX 与离线 HTML 放映稿（提词台/激光笔/画笔）

## 适用场景

- 把周报或季度复盘整理成结构化演示文稿
- 基于公司模板批量翻新旧 PPT 并保留母版
- 把 LaTeX 论文整理成组会汇报，保留公式
- 准备需要提词和现场批注的离线放映

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L3: # dsh-ppt · DeepSeek Harness 演示文稿插件
> L7: 把 Markdown 大纲、Word、Excel、PDF 或保存的 HTML 文件导入 DeepSeek Harness，选主题、逐页修改，再导出 PPTX 或离线 HTML 放映稿。已有 PPTX 可以保留原配色，也可以套用公司母
> L45: 普通对话只显示技能简介。自动化脚本在新对话中先调用 `skill`，将 `name` 设为 `dsh-ppt`。加载成功后，当前对话即可使用 13 个 `ppt_*` 工具。

## 星数曲线

```mermaid
xychart-beta
    title "STARDUSTLC666/dsh-ppt 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 53 --> 102
    line [57, 63, 69, 74, 79, 81, 83, 86, 87, 88, 90, 91, 95, 96, 97, 98]
```

2026-11-29 57 → 2026-12-28 98（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `60e054807346` · [字段定义](../../DATASET.md)*
