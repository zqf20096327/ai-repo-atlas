# Nigel1992/AutoSort-Plus

⭐ 17 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Nigel1992/AutoSort-Plus) · [官网](https://nigel1992.github.io/AutoSort-Plus/) · 个人维护

**Thunderbird 插件：用 AI 自动把邮件分拣到自定义文件夹**

面向 Thunderbird 78+ 的邮件分拣扩展：用户选定邮件后右键触发 AI 批量分析，插件依据内容将邮件移动到自定义文件夹/标签，支持 IMAP 文件夹自动发现、多标签、并行批处理、最近 100 次移动历史。接入 Gemini、OpenAI、Claude、Groq、Mistral 五种云服务商及本地 Ollama；Gemini 支持多 API key 轮换与用量跟踪以应对每 key 每天 20 次的免费额度。邮件内容仅在内存分析、不落盘，密钥加密存储。目前需手动右键操作，后台自动分拣尚未提供，且尚未上架官方商店需手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 分析邮件内容并自动移动到用户自定义文件夹，支持多标签与并行批处理
- 5 种云 AI 服务商 + 本地 Ollama（llama3.2/tinyllama/phi/gemma，无需 API key，支持 CPU-only）
- Gemini 多 key 轮换、用量跟踪与限流管理
- IMAP 文件夹自动发现与自定义分类创建

## 适用场景

- 把收件箱里的邮件按工作/财务/个人等自定义类别自动归档
- 免费 API 额度有限时用多 key 轮换批量处理邮件
- 隐私敏感时用本地 Ollama 在本机完成邮件分类

## 场景标签

 · 领域:效率工具/邮件管理

## 证据(README 行号)

> L9: ### AI-Powered Email Organization for Thunderbird
> L30: ### 🤖 Multi-Provider AI
> L106: **Option 1: AI-Powered Sorting**

## 星数曲线

```mermaid
xychart-beta
    title "Nigel1992/AutoSort-Plus 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5a2b301dd580` · [字段定义](../../DATASET.md)*
