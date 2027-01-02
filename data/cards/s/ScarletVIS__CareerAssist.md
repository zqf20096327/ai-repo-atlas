# ScarletVIS/CareerAssist

⭐ 16 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ScarletVIS/CareerAssist) · 个人维护

**本地优先的桌面求职助手：追踪申请、匹配简历素材**

CareerAssist 是一款管理求职流程的桌面应用：将职位要求与用户自己的工作案例匹配，生成匹配报告，辅助定制简历与面试准备；每条申请将职位、简历版本与后续跟进集中管理。数据存储于本地 SQLite，无需账号或 AI 提供商即可使用比较职位、起草申请、追踪回复等核心功能；接入 AI 后可导入 CV、编辑草稿、分析面试（支持本地 Ollama 或云端 OpenAI/Anthropic）。提供 Windows/macOS/Linux 安装包，并含命令行演示与 Rust 源码构建路径。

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

- 职位要求与个人工作案例匹配，生成报告辅助简历与面试
- 本地 SQLite 存储，无需账号，支持 JSON 备份导出
- 定时搜索从 LinkedIn、hh.ru、Greenhouse 等来源收集职位
- Linux 下可用 Whisper 本地转录通话录音

## 适用场景

- 集中管理多个职位的申请状态与跟进计划
- 从自己的项目经历中挑选素材定制简历
- 面试后本地记录并整理通话笔记
- 设置每日上限后通过支持的表单自动投递简历

## 场景标签

 · 领域:求职/效率工具

## 证据(README 行号)

> L11: Your collection lives on your computer. You can compare jobs, draft applications and track replies without an accou
> L58: Connect an AI provider to import a CV, edit a draft, discuss a posting or analyze an interview. Ollama runs locally

## 星数曲线

```mermaid
xychart-beta
    title "ScarletVIS/CareerAssist 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 16
    line [6, 10, 11, 12, 13, 14, 15, 15]
```

2026-12-18 6 → 2027-01-02 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f92bfd15956c` · [字段定义](../../DATASET.md)*
