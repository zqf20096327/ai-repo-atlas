# zhouwu97/guga-class

⭐ 10 · Dart · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/zhouwu97/guga-class) · [官网](https://zhouwu97.github.io/guga-class/) · 个人维护 · 中文 README

**大学生课程表 App，完整版带自备 API Key 的 AI 学习助手**

基于 Flutter 的本地优先大学生课程表应用，支持 Android/iOS/安卓手表。核心功能：内置 333 个高校教务入口与 319 个适配脚本导入课表，也支持自定义教务网址、WakeUp/CSV/ICS 等文件导入、调课停课记录、考试提醒、桌面小组件与系统日历同步。分应用商店版（不含模型调用代码）与 GitHub 完整版：完整版填入兼容 Chat Completions 的接口与 API Key 后，提供 AI 对话、互动图解、PDF/DOCX 课件研读、长期记忆与复习规划；文档本机解析、按需读取片段，课表数据 AES-256-GCM 加密存本地。许可为 MITNC-1.0，需自备 Flutter/Dart/JDK 21 环境从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 333 个教务入口、319 个适配脚本，支持自定义教务网址与 WakeUp 等文件导入
- 完整版支持 AI 工具调用、互动图解（Guga Lang）、课件研读与复习规划，接口与 API Key 由用户自配
- 课表与聊天记录本地保存，记忆使用 AES-256-GCM 加密，能力权限可逐项控制
- 提供手表版 APK 与 iOS 锁屏实时活动、灵动岛支持

## 适用场景

- 导入学校教务课表，随时查看下一节课教室与考前空档
- 用 AI 从 PDF 课件出题、逐步演示算法并安排复习计划
- 把调课通知截图交给 AI 生成变更提案后应用
- 换手机时通过完整备份 JSON 与 .gugamem 记忆文件迁移数据

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: Guga Class is a source-available, local-first university timetable and student learning assistant for Android and iO
> L40: |GitHub 完整版（`full`）|看课表、离线体验图解，或自备 HTTPS 接口与 API Key 使用 AI 对话|在「关于」检查新版、更新学校适配|
> L165: 只想纯粹看课表、导教务、用桌面小组件和提醒，选**应用商店版**即可（包内不含任何模型调用代码，但仍可复制提示词配合任意外部 AI 导入课表）。想把咕嘎当成日常学习工具，使用互动教学图解、读 PDF/Office 课件、排复习计

## 星数曲线

```mermaid
xychart-beta
    title "zhouwu97/guga-class 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-27 9 → 2027-01-02 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `919020bf7c48` · [字段定义](../../DATASET.md)*
