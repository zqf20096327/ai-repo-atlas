# career-ops-hq/career-ops

⭐ 88,657 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/career-ops-hq/career-ops) · [官网](https://career-ops.org) · 组织维护

**求职者的 AI 求职 agent：本地扫描职位、匹配评分并生成求职材料**

运行在本地、依托现有 AI 编码 CLI（Claude Code/Codex/Qwen/Opencode 等）的求职 agent：粘贴职位后检查招聘信息是否仍有效、按真实 CV 做 1-5 匹配评分、生成 ATS 友好的定制 CV 与求职信 PDF（HTML+Playwright 管线）、起草申请邮件与 LinkedIn 私信（仅草稿，从不代发）、记录申请管线并提供拒绝模式分析与面试准备。数据全部留在本机，无遥测；通过 npx/npm 安装，也可作为 Claude Code 插件运行。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 55,464 位贡献者
- 涨星:近 1 天 **+212**(自 20261016 起算)
- 安装:npm 包 `@santifer/career-ops` 月下载 8,169
- 平台:— · 协议:OPENAI-API / OLLAMA

## 能力要点

- A-H 评估：逐条需求权重的 CV 匹配评分与职位真实性检查
- ATS PDF 生成、求职信、邮件与联系人草稿（从不自动提交/发送）
- 180+ 公司门户扫描，覆盖 Ashby/Greenhouse/Lever/Wellfound
- 申请管线 TUI 仪表盘、拒绝模式与漏斗统计

## 适用场景

- 申请前判断一个职位值不值得投
- 为每个 JD 定制 ATS 友好的简历和求职信
- 追踪申请进度并分析被拒模式
- 准备面试并起草薪资谈判话术

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L78:  Open source. Local. In the AI CLI you already use. Free and local models included.
> L109: - **Not you?** It scores the role against your real CV and tells you to skip a weak fit. You can override it.
> L178: claude   # or codex / qwen / opencode / agy / grok — open your AI CLI here

## 星数曲线

```mermaid
xychart-beta
    title "career-ops-hq/career-ops 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 82540 --> 89213
    line [83096, 83342, 83546, 83781, 83947, 84043, 84192, 84444, 84845, 85059, 85228, 85363, 85526, 85806, 86072, 86306, 86508, 86611, 86793, 87232, 87676, 87880, 88024, 88151, 88307, 88657]
```

2026-11-17 83,096 → 2026-12-16 88,657（+5,561）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ee8f06d4d030` · [字段定义](../../DATASET.md)*
