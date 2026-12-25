# priyanshusharan-cmd/campusiq

⭐ 46 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/priyanshusharan-cmd/campusiq) · [官网](https://priyanshusharan-cmd.github.io/campusiq/) · 个人维护

**大学生的时间表/考勤/成绩管理应用，AI 可选、本地优先**

Expo/React Native 构建的大学生伴侣应用，整合课表、考勤与 SGPA/CGPA 计算：支持按日/周/月查看课表、考勤缺勤推演、期末分数规划、PDF 报告导出。AI 部分为可选：可拍照让模型读取课表或成绩单生成待审核的导入提案（保存前逐行确认），无 AI 模式仍可手动录入并完成全部计算。无后端与账号，数据存于设备；AI 通过用户自备 API key 或本机 Ollama 运行，按优先级依次请求。提供 Android APK、iOS IPA 与 GitHub Pages 网页版，桌面端为网页布局。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从照片读取课表/成绩单并生成可逐行审核的导入提案
- 考勤/SGPA/CGPA 计算为本地纯函数，不依赖 AI
- 自备 AI：Google AI Studio key、Anthropic/OpenAI API key 或本机 Ollama
- 无后端无账号，数据留存在设备本地

## 适用场景

- 把群聊里的课表照片导入并管理整个学期的课表与考勤
- 计算能否翘课、回到 75% 考勤还差几节课
- 规划期末各科需要考多少分才能达到目标 SGPA
- 用本机 Ollama 免费运行 AI 读取成绩单

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **A college companion that turns scattered timetables, attendance records and marksheets into one clear picture of s
> L89: |✨ **Ask**|Ask about your semester, or let AI read a timetable or marksheet photo for you to check. Past chats stay
> L164: |💻 **Your Computer**|Ollama with `gemma4:e4b-it-qat`, on the same Wi-Fi|Free|
> L165: |📴 **Without AI**|Nothing|Free. It answers from your saved data and marks attendance, but can't read photos|

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusharan-cmd/campusiq 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-26 46 → 2026-12-25 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `29dbbd55c291` · [字段定义](../../DATASET.md)*
