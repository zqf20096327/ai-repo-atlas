# luumlabs/aula

⭐ 133 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/luumlabs/aula) · [官网](https://luumlabs.github.io/aula/) · 个人维护

**开源 AI 家教应用：把笔记课件变成课程、抽认卡和模拟考**

面向学生和学习者的桌面 AI 家教应用，覆盖 Windows/macOS/Linux（另有 Android 客户端连接主机）。核心流程是把 PDF、幻灯片、Moodle/Canvas 课程材料转成带插图的课程、水彩动画演示、抽认卡与限时模拟考；FSRS 算法安排复习间隔，错题本按 1/3/7/16/35 天回访。模型接入方式多样：Claude/ChatGPT 订阅、API key 或本地模型（内置 llama.cpp 下载、或对接 Ollama/LM Studio）。可完全离线运行，部分功能（Lab 实验、来源检索）无需模型即可使用。目前处于 early access。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 llama.cpp 下载本地模型，离线生成课程与问答，无需 API key
- FSRS 间隔复习与错题回访调度（1/3/7/16/35 天）
- Moodle/Canvas 浏览器登录导入课程材料
- 聊天内交互式模拟、Lab 实验与离线 HTML 网站生成

## 适用场景

- 考前用真实题量与分值的限时模拟考定位薄弱知识点
- 把课堂 PDF 和幻灯片一键转成抽认卡与复习计划
- 无网络环境下用本地模型继续学习和提问

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L5:  Aula · An open-source AI tutor
> L34: Run Qwen4-35B-A3B on your own computer with Aula’s built-in
> L212: Already pay for ChatGPT or Claude? Aula uses that plan. If not, it can set up a free AI on your computer that work

## 星数曲线

```mermaid
xychart-beta
    title "luumlabs/aula 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 61 --> 139
    line [67, 68, 71, 72, 74, 75, 79, 82, 83, 85, 87, 95, 102, 105, 106, 119, 122, 127, 133]
```

2026-11-19 67 → 2026-12-18 133（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b556591c542d` · [字段定义](../../DATASET.md)*
