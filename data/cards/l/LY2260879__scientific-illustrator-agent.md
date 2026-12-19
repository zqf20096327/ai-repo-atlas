# LY2260879/scientific-illustrator-agent

⭐ 319 · Python · 推送 2026-12-09 · [GitHub](https://github.com/LY2260879/scientific-illustrator-agent) · 个人维护 · 中文 README

**让 AI Agent 在 Adobe Illustrator 中生成可编辑科研插图的技能**

该仓库以 Agent Skill 形式连接 AI Agent 与桌面版 Adobe Illustrator：Agent 解读自然语言需求或参考图像后生成经过校验的 FigureSpec JSON，再经 Python COM 桥与可复用 JSX 脚本渲染为原生矢量对象与可编辑文本，输出 .ai 文件、PNG 预览、规格与渲染日志。支持逐元素顺序绘制与可选的 2–30 光标集群演示。Python CLI 本身不含语言模型或 OCR，图像解读由宿主 Agent 完成；仅支持 Windows 10/11 交互桌面会话，需已安装的正版 Illustrator，且不支持位图描摹与复杂插图复原。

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

- Agent 生成经校验的 FigureSpec，渲染为原生可编辑矢量与文本对象
- 支持投影 3D 体块、原生渐变与逐元素顺序绘制（可选 GIF 回放）
- 可选 2–30 彩色光标集群演示（本地 Tk 窗口动画）
- 每次渲染产出 .ai/.png/.spec.json/.registry.json/.jsx.log

## 适用场景

- 把工作流程图、示意图重建为 Illustrator 中可继续编辑的矢量图
- 根据参考图在 Illustrator 中生成可编辑文本的科研图示
- 演示场景下用多光标展示图形逐区域绘制过程

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Scientific Illustrator Agent connects AI agents to desktop Adobe Illustrator through Python, Windows COM and ExtendS
> L30: The Python CLI does not contain a language model or an OCR service. Image interpretation and specification authorin
> L45: - Windows 10/11 with an interactive desktop session.

## 星数曲线

```mermaid
xychart-beta
    title "LY2260879/scientific-illustrator-agent 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 297 --> 321
    line [299, 303, 306, 307, 310, 312, 316, 319]
```

2026-12-10 299 → 2026-12-19 319（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `50811c3915c1` · [字段定义](../../DATASET.md)*
