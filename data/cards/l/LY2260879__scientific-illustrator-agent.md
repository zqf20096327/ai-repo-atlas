# LY2260879/scientific-illustrator-agent

⭐ 378 · Python · 推送 2026-12-31 · [GitHub](https://github.com/LY2260879/scientific-illustrator-agent) · 个人维护 · 中文 README

**让 agent 在 Illustrator 中生成可编辑科研插图的技能**

一个面向科研绘图的 Agent Skill：将想法或参考图转为可编辑的矢量图形，输出 Adobe Illustrator 原生对象或独立 SVG，两种后端共用同一场景描述。提供顺序绘制、2–30 光标的多光标群绘和实验性单笔 Pen 三种绘制模式；交付前有几何检查、参考探针与交付审计（delivery plan + check）。CLI 不含 OCR 或语言模型，需由 Codex 等外部 agent 解释请求；Windows 需已授权的本地 Illustrator，SVG 后端无需 Adobe 软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种绘制模式：顺序绘制、多光标群绘（2–30 光标）、实验性 Pen 模式
- SVG 后端仅用标准库即可运行，无需 Adobe 软件
- 语义矢量重建：按科学含义分组对象，保留可编辑路径与文本
- 交付审计流程：delivery plan、verify check 与证据记录

## 适用场景

- 把论文参考图重建为可编辑的矢量插图
- 为论文生成图形摘要并保持文字可编辑
- 通过 Codex 等对话 agent 从描述直接绘制科研示意图

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Draw editable scientific figures in Adobe Illustrator or as standalone SVG.** In v0.6.0, both backends use the sam
> L111: **With Codex** or another agent that can load a Skill and run local commands, try this request.

## 星数曲线

```mermaid
xychart-beta
    title "LY2260879/scientific-illustrator-agent 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 292 --> 385
    line [299, 303, 306, 307, 310, 312, 316, 319, 327, 332, 344, 348, 351, 354, 359, 364, 369, 377, 378, 378]
```

2026-12-10 299 → 2027-01-02 378（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f2619747aa0e` · [字段定义](../../DATASET.md)*
