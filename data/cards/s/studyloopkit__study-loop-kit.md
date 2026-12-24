# studyloopkit/study-loop-kit

⭐ 6 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/studyloopkit/study-loop-kit) · [官网](http://studyloopkit.org/) · 个人维护

**家长用复习工具包：外部 AI 助手按教材照片生成课程与影片**

面向小学家庭的学习循环工具包：应用本体无 AI、无账号，数据留在本地设备。内容由用户自己的编程助手（Claude Code、Codex、Cursor 等）按 SETUP.md 流程生成——从教材照片写出 lesson.json，再经 python3 slk.py make 生成课程影片、诊断测验、PDF 摘要与练习页。应用负责每日十分钟复习循环：区分独立作答与需帮助作答、一周后复测、支持拍照批改。手机/平板浏览器直接打开即可用，Android 有 APK，桌面用 git clone 加两条命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用本体无 AI：助手生成内容，App 执行每日复习循环
- slk.py setup/make 从教材照片生成课程、影片与 PDF
- 拍照交外部助手批改，或屏幕点选作答
- 三语文档（阿拉伯语/法语/英语）与家庭课程共享画廊

## 适用场景

- 用孩子的课本照片生成带讲解影片的复习课
- 每天十分钟安排当日该测、该练的题目
- 把纸质练习页拍照发给 AI 助手批改
- 下载或共享同年级其他家长制作的课程

## 场景标签

 · 领域:教育/家庭学习工具

## 证据(README 行号)

> L10: 5. The app has no AI and no account. Your own assistant (any chat) writes lessons and helps when the app asks.
> L14: > **Quickest start: a coding assistant on a computer** (Claude Code, Codex, Antigravity, Cursor…). You type no
> L39: > before installing Python if needed. From the book photos it writes `lesson.json` and `film-script.json`, then run

## 星数曲线

```mermaid
xychart-beta
    title "studyloopkit/study-loop-kit 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-05 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `50dea39e5082` · [字段定义](../../DATASET.md)*
