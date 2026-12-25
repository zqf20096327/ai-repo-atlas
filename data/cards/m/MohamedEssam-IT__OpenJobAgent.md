# MohamedEssam-IT/OpenJobAgent

⭐ 3 · Python · 推送 2026-12-15 · [GitHub](https://github.com/MohamedEssam-IT/OpenJobAgent) · [官网](https://messam-it.site) · 个人维护

**过滤 LinkedIn 职位并自动发送定制求职邮件的桌面助手**

开源桌面助手，监控目标招聘者和搜索动态中的 LinkedIn 帖子，按用户画像严格过滤职位，并将附 CV 的定制求职邮件经 SMTP 自动发送。支持多家 AI 提供商（含本地 Ollama）与多种 SMTP 预设，内置可配置匹配阈值、基于哈希的去重与配额保护、GUI 配置界面及 Windows 计划任务定时运行；首次运行建议开启 TEST_MODE 验证匹配结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 AI 提供商支持，含 100% 本地运行的 Ollama
- Gmail/Outlook/Yahoo/Zoho/自定义 SMTP 预设
- 可配置阈值的严格职位过滤与去重/配额保护
- GUI 配置与 Windows Task Scheduler 定时后台运行

## 适用场景

- 自动监控目标招聘者的 LinkedIn 职位动态
- 按个人画像筛选匹配岗位后自动投递邮件
- 用本地模型（Ollama）零 API 费用运行求职自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An open-source, multi-AI, multi-SMTP desktop assistant that monitors LinkedIn posts from target recruiters and searc
> L25: - **Multi-AI Support:** Works with Google Gemini, OpenAI, Groq, DeepSeek, OpenRouter, **Ollama (100% free & local)*

## 星数曲线

```mermaid
xychart-beta
    title "MohamedEssam-IT/OpenJobAgent 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `82d3f7e5395f` · [字段定义](../../DATASET.md)*
