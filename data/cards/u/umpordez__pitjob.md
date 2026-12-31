# umpordez/pitjob

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/umpordez/pitjob) · [官网](https://www.npmjs.com/package/pitjob) · 个人维护

**本机运行的求职助手：抓取约140个招聘站并按简历打分**

pitjob 是一个在本机运行的求职管理工具：抓取约 140 个招聘网站与公司招聘页，把职位存入本地 PostgreSQL，由用户选择的 AI 模型对每个职位按简历打 0-100 分并给出匹配理由、远程地区限制核查、公司背景与申请文本生成。提供网页收件箱、CLI 命令、MCP 接口供 Claude/Cursor 等 AI 应用读写数据，支持 ChatGPT/claude.ai 经隧道接入。无 AI 配置时仍可读站与看板，仅无打分。可执行文件未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取约 140 个招聘站与 123 个远程公司页，仅用公开 feed/API
- AI 按简历打分并逐条核对要求，支持多模型（Claude/ChatGPT/Gemini/DeepSeek/Ollama 等）
- MCP 接口让 Claude、Cursor 等 AI 应用读写本机职位数据
- 解析回复邮件自动推进申请状态，生成求职信与面试准备材料

## 适用场景

- 每天自动收集各招聘站职位并按我的简历排序
- 让 AI 写求职信和申请表文本
- 跟踪已投递的申请并提醒跟进
- 用 Ollama 本地模型处理简历数据不出机器

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: You give it your resume. It reads around 140 job sites and company pages, an AI
> L106: 3. It scores. The AI reads the new jobs against your profile and gives
> L30:  it. If not, you pick one. No AI works too, you just get no scores.

## 星数曲线

```mermaid
xychart-beta
    title "umpordez/pitjob 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2cbbe36b3f94` · [字段定义](../../DATASET.md)*
