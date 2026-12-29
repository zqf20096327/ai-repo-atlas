# ScarletVIS/CareerAssist

⭐ 14 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ScarletVIS/CareerAssist) · 个人维护 · 中文 README

**本地优先的求职管理桌面应用：匹配经历、定制简历、追踪投递**

Tauri 2 构建的跨平台求职管理桌面应用，核心机制是把职位要求匹配到用户自己的工作案例库，生成匹配报告用于选择简历素材和面试话题；支持职位比较、简历定制、申请信撰写、后续跟进追踪与面试笔记。数据存于本地 SQLite，无需账号即可使用。AI 为可选项：接入 provider 后可导入 CV、编辑草稿、分析面试；支持本地 Ollama 与 OpenAI/Anthropic 云端通道。提供安装包，也可从源码构建。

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

- 职位要求与个人工作案例的匹配报告，用于简历与面试准备
- 本地 SQLite 存储，无账号、无 AI provider 也可完整使用
- 定时搜索聚合 LinkedIn、hh.ru、Greenhouse、Lever、Ashby 等来源职位
- Linux 上可用 Whisper 本地转录通话录音

## 适用场景

- 集中管理多个职位的投递状态与后续跟进
- 根据职位要求从自己的经历中挑选简历素材
- 面试前查看匹配案例并准备话题
- 用本地模型起草和润色申请信

## 场景标签

 · 领域:职业发展/求职工具

## 证据(README 行号)

> L9: CareerAssist is a desktop app for managing your job search. It matches job requirements to **examples from your own 
> L58: Connect an AI provider to import a CV, edit a draft, discuss a posting or analyze an interview. Ollama runs locally

## 星数曲线

```mermaid
xychart-beta
    title "ScarletVIS/CareerAssist 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 5 --> 15
    line [6, 10, 11, 12, 13, 14, 14]
```

2026-12-18 6 → 2026-12-29 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21a58a7a981d` · [字段定义](../../DATASET.md)*
