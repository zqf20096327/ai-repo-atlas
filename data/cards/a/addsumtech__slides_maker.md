# addsumtech/slides_maker

⭐ 759 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/addsumtech/slides_maker) · [官网](https://slides.addsumtech.com/) · 组织维护 · 中文 README

**在 AI 助手中将论文/代码/文档生成为可编辑 PPTX 的技能**

slide-maker 是一个运行于支持 skills 的 AI 助手（Claude Code、Codex 等）的开源技能：输入论文、仓库、文档或主题，经访谈、内容规划、美术指导、构建、渲染与检查的多角色流水线生成可在 PowerPoint 中编辑的原生 PPTX。内置 30 套模板（各含两套配色与七种页型），支持 16:9、4:3、1:1、3:4、9:16、A4 等画幅，输出含逐页演讲者备注、点击构建动画、PDF 与浏览器预览，并提供 fast/standard/thorough/none 四档独立评审。运行消耗用户已有的 AI 订阅或 API 额度，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 流水线：内容规划、美术指导、构建与独立 critic 循环至一致同意
- 生成原生可编辑 PPTX：真实文本框、形状与图表对象而非截图
- 对已构建文件做确定性检查：溢出、重叠、字体、对比度与数字溯源
- 30 套模板、6 种画幅、本地存储的记忆文件（memory.py）复用偏好

## 适用场景

- 把论文转成实验室组会演讲的 PPT
- 为课堂或培训快速生成课件
- 为融资路演准备演示文稿并通过 thorough 评审
- 把公司品牌规范提取为可复用的设计偏好

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: slide-maker is an open-source AI skill for creating editable presentations. It runs in AI assistants that support s
> L194: 5. View and review. See the first render, then choose the review tier. Independent reviewers check content and des

## 星数曲线

```mermaid
xychart-beta
    title "addsumtech/slides_maker 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 688 --> 765
    line [694, 699, 704, 709, 711, 715, 719, 721, 723, 724, 727, 730, 733, 734, 736, 737, 739, 744, 747, 751, 754, 755, 757, 759]
```

2026-11-26 694 → 2026-12-25 759（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `fa8a844ac673` · [字段定义](../../DATASET.md)*
