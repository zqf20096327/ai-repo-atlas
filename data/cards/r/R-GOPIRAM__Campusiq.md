# R-GOPIRAM/Campusiq

⭐ 51 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/R-GOPIRAM/Campusiq) · 个人维护

**面向大学生的课表/出勤/GPA 追踪应用，支持 AI 导入**

用 Expo 和 React Native 编写、覆盖 iOS/Android/Web 的大学生应用，把课表、出勤记录与成绩单整合为统一视图：提供周一至周日的课表管理、按科目细分与目标对比的出勤追踪、SGPA/CGPA 学期记分卡、成绩预测、作业与考试提醒、报告导出及主题个性化。AI 功能基于 Gemma，可通过 Google API key 或连接本机 Ollama 运行，从照片导入课表/成绩单，导入行需逐行确认后才保存。无后端、无账号，数据存于本地设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 从课表照片/成绩单截图准备导入，保存前逐行人工确认
- 无后端、无账号、无内置 AI key，数据留在本地设备
- 出勤按科目对比目标，支持『还差几节课回到 75%』类问题
- SGPA/CGPA 记分卡与成绩预测（externals 目标推算）

## 适用场景

- 把群聊里的模糊课表照片直接导入为结构化课表
- 追踪出勤并判断明天是否能翘某节课
- 推算期末外部考试需要多少分达到目标 SGPA
- 追踪作业截止与考试倒计时提醒

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: **No backend, no account, no bundled AI key.** Every build is self-contained. Your data stays on your device, and A
> L43: |Timetable|Organize Monday to Sunday schedules, lecture and lab slots, rooms, weekly classes and dated extra classe

## 星数曲线

```mermaid
xychart-beta
    title "R-GOPIRAM/Campusiq 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 55
    line [10, 9, 41, 49, 51]
```

2026-12-17 10 → 2026-12-24 51（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d5000ed92fb4` · [字段定义](../../DATASET.md)*
