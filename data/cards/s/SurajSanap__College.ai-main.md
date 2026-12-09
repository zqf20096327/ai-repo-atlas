# SurajSanap/College.ai-main

⭐ 44 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/SurajSanap/College.ai-main) · [官网](https://surajsanap.github.io/College.ai-main/) · 个人维护

**面向学生与求职者的 AI 学习求职工具集（PDF 问答/简历/面试）**

开源学习与求职工作台，包含 AI 对话、PDF 问答（支持扫描件与粘贴文本）、简历分析与 ATS 技能匹配、英语/日语 AI 面试练习、求职记录、竞赛日历、项目计划生成与文献检索等工具。浏览器端以 Qwen 2.5 0.5B Instruct 在本地设备生成文本，无需 API key；服务器方可配置 Gemini/OpenAI 密钥启用云模型。需 Python 3.12 与 Node.js 22.12+，git clone 后本地运行 FastAPI；公网部署带付费密钥时需鉴权与预算控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端本地设备 AI：Qwen 2.5 0.5B Instruct，无需 API key，文档留在本地
- PDF 问答含页码引用，支持英语/日语扫描件与可选混合检索
- 简历/ATS 工具默认本地证据审查，无需生成模型下载
- AI 面试支持流式本地回复、可中断语音与可下载辅导报告

## 适用场景

- 对自己的 PDF 讲义或论文提问并核对引用页码
- 投递前对照职位要求做简历修改与技能匹配
- 用英语或日语练习面试并获取辅导报告
- 记录求职申请状态并导出 JSON 备份

## 场景标签

`科研工具` `文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: College.ai is an open-source workspace for studying, research, interview practice, and job applications. It starts i
> L55: **On-device AI** generates text with Qwen 2.5 0.5B Instruct in a browser worker. Your first request downloads about
> L9: |AI Lens|Chat in a scrollable conversation, save learning preferences, or attach an image with a configured cloud mo

## 星数曲线

```mermaid
xychart-beta
    title "SurajSanap/College.ai-main 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-06 44 → 2026-12-09 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aa7461ef37bb` · [字段定义](../../DATASET.md)*
