# Raidriar7170/browser-use-vision

⭐ 10 · Python · MIT · 推送 2026-06-26 · [GitHub](https://github.com/Raidriar7170/browser-use-vision) · 个人维护 · 中文 README

**为 browser-use Agent 提供视觉 grounding 增强的插件**

以类继承方式扩展 browser_use.Agent 的无侵入插件，在 DOM 解析之外加入视觉管线：SoM 截图标注为可点击元素编号，Florence-2-large 提供文本+边界框提取与区域描述，并按 DOM 置信度评分门控视觉调用以降低开销。附带 FastAPI 视觉推理服务与 16 任务 benchmark，全部成功率采用 DOM/URL/实时 API 客观校验而非 Agent 自报。README 中数据来自作者自测消融实验；完整视觉管线需 GPU 机器运行视觉服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SoM 标注 + Florence-2 OCR/区域检测的视觉 grounding 管线
- 继承 browser_use.Agent 的无侵入扩展，零上游代码修改
- DOM 置信度评分门控视觉调用（15 次对全开 35 次）
- 16 任务 benchmark 全部采用客观校验（DOM/URL/实时 API）

## 适用场景

- 为 browser-use Agent 处理无文本标签的纯图标 UI
- 为 Canvas/SVG 渲染内容提供视觉识别
- 在控制视觉推理开销的前提下增强浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **为热门开源 browser-use 浏览器 Agent 框架提供视觉 Grounding 增强插件——让 Agent 不仅能读 DOM，还能"看见"页面。**
> L82:     subgraph agent["VisionEnhancedAgent — 继承 browser_use.Agent（零侵入）"]
> L148: 在截图上为交互元素叠加编号标签，让 LLM 在决策时有视觉参照索引。

## 星数曲线

```mermaid
xychart-beta
    title "Raidriar7170/browser-use-vision 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `27bf683b6b1a` · [字段定义](../../DATASET.md)*
