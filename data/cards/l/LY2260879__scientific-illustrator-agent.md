# LY2260879/scientific-illustrator-agent

⭐ 344 · Python · 推送 2026-12-21 · [GitHub](https://github.com/LY2260879/scientific-illustrator-agent) · 个人维护 · 中文 README

**让 agent 在 Adobe Illustrator 中绘制可编辑科研插图的 Skill**

以 Agent Skill 形式提供的科研绘图工具：agent 根据描述或参考图生成 FigureSpec（布局与几何），经渲染在 Windows/macOS 的本地 Adobe Illustrator 中产出原生路径、分组与文本，可在 Illustrator 中逐元素编辑。机制上采用最小充分对象表示保留曲线连续性与层叠顺序，提供交付审计脚本（verify_delivery）核验声明的编辑与文件一致性；CLI 无内置 OCR 或语言模型，截图原始尺寸无法可靠还原，需人工复核科学含义。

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

- 生成原生可编辑对象：路径、分组、文本与原生渐变
- 顺序逐元素绘制与可选 2–30 光标的多光标演示模式
- FigureSpec 自动布局与参考图归一化放置
- 交付审计：预检、编辑映射证据与文件一致性检查

## 适用场景

- 从文字描述生成可继续编辑的科研流程图
- 将参考示意图重建为 Illustrator 原生矢量对象
- 绘制 SOC 图文摘要、仪器与粒子结构示意
- 清理既有 SVG 的受支持矢量子集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **Create editable scientific figures in Adobe Illustrator on Windows and macOS.** With semantic vector reconstructio
> L32: Geometry checks cover supported object structure. Optional reference probes compare selected pixels on aligned imag
> L69: **With Codex** or another agent that can load a Skill and run local commands, try this request.

## 星数曲线

```mermaid
xychart-beta
    title "LY2260879/scientific-illustrator-agent 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 295 --> 348
    line [299, 303, 306, 307, 310, 312, 316, 319, 327, 332, 344]
```

2026-12-10 299 → 2026-12-22 344（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7368b0299841` · [字段定义](../../DATASET.md)*
