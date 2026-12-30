# Avinashistoocool/Agnostos-v2

⭐ 15 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/Avinashistoocool/Agnostos-v2) · [官网](https://avinashistoocool.github.io/Agnostos-v2/) · 个人维护

**帮学生匹配教授并起草/定时发送科研实习冷邮件的 CLI**

面向寻找科研实习机会的学生的开源命令行工具：读取简历 PDF/DOCX，先用本地 NLP 免费过滤与排名教授名单，通过 OpenAlex 检索教授近期论文，再调用 LLM 为每位教授生成定制冷邮件草稿并写入 xlsx 工作簿；经配置的 SMTP 账户按节奏定时发送（默认关闭 live、需显式确认），并起草回复。默认 LLM 提供方为 Groq 免费层，也支持 OpenAI 或兼容网关。提供 Windows 安装包、macOS 打包脚本、pip 安装与 Docker 镜像，另有 PySide6 桌面应用封装同一套 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 NLP 免费预筛 + 成本门控后再调 LLM 的流水线
- 通过 OpenAlex 自动发现并核实教授近期论文（discover/verify 命令）
- live 发送默认关闭，需输入确认短语且受每日上限 40 封等节奏限制
- Windows 安装包、PySide6 桌面应用、pip 与 Docker 多种分发形式

## 适用场景

- 把自己的简历与教授名单批量匹配套磁并生成个性化邮件
- 从研究主题出发自动构建教授候选名单
- 用 SMTP 账户按人类化节奏定时发送并跟踪回复

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: **Agnostos** is a free, open-source tool that helps students land research internships. It finds professors whose re
> L15: An autonomous, token-efficient pipeline for research internship outreach. Agnostos matches your CV against prospect
> L27: **The local tool is free and open source.** The default provider is Groq, which offers a free tier subject to its c

## 星数曲线

```mermaid
xychart-beta
    title "Avinashistoocool/Agnostos-v2 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-30"]
    y-axis "stars" 13 --> 21
    line [20, 19, 18, 16, 14, 15, 15]
```

2026-12-01 20 → 2026-12-30 15（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `668fdae52189` · [字段定义](../../DATASET.md)*
