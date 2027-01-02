# rachidd31/pathOfLearning

⭐ 6 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rachidd31/pathOfLearning) · 个人维护

**面向学习者的本地自托管 AI 导师，以可视化方式讲解概念**

基于 Next.js 的自托管 AI 导师应用：用户指定想学的概念，系统定位知识缺口并逐概念讲解，输出形式包括 Manim 动画视频、浏览器沙箱内可拖拽的实时模拟、Brilliant 式交互课程、手写风格笔记与间隔重复记忆卡。支持 38 种职业角色做跨领域类比，教学技巧以 SKILL.md 文件形式组织成技能树。模型自带（云 API key 或本地 Ollama），密钥保留在服务端，无遥测，可选 Supabase 同步进度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 Manim 动画视频，渲染失败自动修复重试
- 浏览器沙箱内运行可交互的实时模拟与课程组件
- 教学技巧为 SKILL.md 文件，用户可自行编写扩展
- 支持 PDF/扫描件导入并生成带引用的 MCQ 课程包

## 适用场景

- 我想通过动画和交互模拟理解微积分等抽象概念
- 用自己的 API key 或本地模型私下学习，不留记录
- 把医学 PDF 讲义转成带测验和记忆卡的课程

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: ### The open-source AI tutor that **shows** you, instead of only telling you.
> L87: `/manim` writes and renders a real Manim animation on your computer, with a progress bar. If a render fails, it is 
> L117: Requirements: **Node.js 20+** and one model provider (cloud API key or local Ollama).

## 星数曲线

```mermaid
xychart-beta
    title "rachidd31/pathOfLearning 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-24 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1b709628df14` · [字段定义](../../DATASET.md)*
