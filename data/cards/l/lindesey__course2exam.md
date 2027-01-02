# lindesey/course2exam

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lindesey/course2exam) · 个人维护 · 中文 README

**把课件生成知识地图、复习资料和模拟试卷的本地学习工具**

本地运行的 Python 应用：解析 .pptx/.ppt 课件，公式提取不到时将页面渲染成图片并用 qwen-vl-ocr 转为 LaTeX；随后调用 DeepSeek API 生成三层级考点树、逐考点复习资料和 15 题模拟试卷，交卷自动判分并按薄弱考点再出一套。结果存浏览器 localStorage，可导出 JSON 或 PDF。需联网调 API，简答题靠自评，输入上限约 2.2 万字，OLE 公式正确渲染依赖 Windows + PowerPoint。面向需要把课件转为复习与测验材料的学生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 课件解析（.pptx 直接解析，.ppt 经 LibreOffice 转换）并保留页码
- qwen-vl-ocr 将公式页图片转为 LaTeX，MathJax 本地渲染
- 生成考点树、复习资料与 15 题模拟试卷，判分后按薄弱考点补出卷子
- 自带 4 份真实课件的生成结果，可离线查看 demo

## 适用场景

- 把一份课件变成可复习的知识地图和复习资料
- 考前生成模拟试卷练习并定位薄弱考点
- 处理含大量公式的数学/理工课件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: 一个本地运行的 AI 学习工具：把 `.pptx` / `.ppt` 课件变成可以复习、可以练、可以测的三件套，并形成「学 → 练 → 测 → 补」的闭环。
> L12: - **公式识别** — 课件里的 MathType / OLE 公式文字提取不到时，自动把每页渲染成图片，用 `qwen-vl-ocr` 转成 LaTeX（保留下标、上标）。

## 星数曲线

```mermaid
xychart-beta
    title "lindesey/course2exam 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bee06c7368f3` · [字段定义](../../DATASET.md)*
