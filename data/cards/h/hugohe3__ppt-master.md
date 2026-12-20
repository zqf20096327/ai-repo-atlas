# hugohe3/ppt-master

⭐ 85,649 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**让 AI 从文档或主题生成本地可编辑的 PowerPoint 幻灯片**

以 Python 工具包形式运行于具备 agent 能力的 AI 工具（如 Claude Code、Cursor）内部：用户提供主题或源文件（PDF、DOCX、网页等），AI 在本地完成分析、排版与导出，生成含母版、原生形状、Excel 数据图表和表格、切换动画及旁白配音的 .pptx。数据默认留在本机，仅 AI 模型调用及可选的搜索、图像、语音服务走外部。安装仅需 Python 3.10–3.14 与 requirements.txt，无需编程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 36,25 位贡献者
- 涨星:近 1 天 **+511**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 生成保留 PowerPoint 原生对象模型的 .pptx（母版/形状/图表/表格）
- 支持从自有 .pptx 模板填充内容并保留设计
- 本地 Python 工具计算 39 种信息图布局并测量中英文文本
- 除模型调用外整条流水线在本机运行，无平台绑定

## 适用场景

- 把 PDF 或 Word 文档转成可在 PowerPoint 中继续编辑的幻灯片
- 按自有品牌模板批量生成汇报用 PPT
- 为成稿演示文稿添加原生切换、动画和旁白配音

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L45: > **Editable is already table stakes — what sets PPT Master apart is native depth.** It delivers a real PowerPoint:
> L80: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L136: **All you need to install is Python 3.10–3.14.** Everything else comes with one line — `pip install -r requirement

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 78182 --> 86327
    line [78860, 79068, 79268, 79579, 80187, 80496, 80773, 80964, 81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649]
```

2026-11-21 78,860 → 2026-12-20 85,649（+6,789）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0454f51b6d5d` · [字段定义](../../DATASET.md)*
