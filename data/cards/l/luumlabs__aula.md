# luumlabs/aula

⭐ 95 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/luumlabs/aula) · [官网](https://github.com/luumlabs/aula/releases/latest) · 个人维护 · 中文 README

**面向学生的开源 AI 学习应用：把课程资料变成课程、练习与闪卡**

桌面端学习应用：导入讲义、幻灯片、试卷或从 Moodle/Canvas 拉取资料，生成课程、即时判分的练习、带 FSRS 间隔重复的闪卡和模拟考试；AI 导师在自建笔记中检索并给出页码引用。支持 Claude/ChatGPT 订阅、多家 API key 或本地 LLM（llama.cpp/Ollama/LM Studio），数据存于本地文件、无账号无追踪。Electron 构建，提供 Windows/macOS/Linux/Android 安装包，也可从源码或 Docker 以服务器方式运行。README 标注处于 early access。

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

- AI 导师基于用户笔记检索作答并引用页码
- FSRS 间隔重复闪卡与错题回顾日程（1/3/7/16/35 天）
- 本地 LLM 离线运行，自动按 RAM 推荐并下载模型
- Windows/macOS/Linux 安装包及 Android 窗口客户端

## 适用场景

- 把讲义和幻灯片转成课程、练习和闪卡复习
- 按真实考试结构做限时模拟考并补练错题
- 无网络环境用本地模型离线学习
- 从 Moodle/Canvas 导入学校课程资料

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  Turn your class notes into a course, with an AI tutor that studies it with you.
> L29: ### AI tutor
> L130: - **A model on your computer**: nothing to set up. Aula suggests one that fits your RAM and downloads `llama.cpp` 

## 星数曲线

```mermaid
xychart-beta
    title "luumlabs/aula 星数(近 20 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13 --> 93
    line [19, 24, 41, 52, 54, 59, 65, 66, 67, 68, 71, 72, 74, 75, 79, 82, 83, 85, 87, 87]
```

2026-11-10 19 → 2026-12-08 87（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e081bf3130af` · [字段定义](../../DATASET.md)*
