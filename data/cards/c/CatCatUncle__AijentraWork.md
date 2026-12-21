# CatCatUncle/AijentraWork

⭐ 470 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/CatCatUncle/AijentraWork) · [官网](https://aijentra.com/ai-office/) · 组织维护 · 中文 README

**本地 AI 办公智能体，交付可编辑的 PPT/Word/Excel**

桌面版与服务端形态的 AI 办公智能体：接收一句自然语言任务后自行规划、调用工具并验收，交付 PPTX/DOCX/XLSX/HTML 等真实文件而非聊天回复。个人可下载 Mac/Windows 安装包直接使用；企业提供多租户、席位与私有化部署（Docker+HTTPS）。模型可接云 API（DeepSeek/通义/智谱/Kimi/OpenRouter/Ollama 等）或本机 Claude Code/Codex CLI；技能以 Markdown 文件形式挂载，内置命令审批、沙箱、四档权限与审计日志。许可为 PolyForm Noncommercial，商用需单独购买授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话任务直接产出可编辑的 PPTX/DOCX/XLSX/HTML 文件
- 支持云 API、Ollama 本地模型及本机 Claude Code/Codex 作执行引擎
- 技能通过 skills/<名字>/skill.md 纯 Markdown 挂载，存盘即生效
- Docker 一键部署多租户服务端，含审批、沙箱与审计日志

## 适用场景

- 把会议纪要、表格数据整理成能继续编辑的汇报 PPT/Word
- 定时抓取新闻或天气生成晨报并推送到飞书
- 企业内网私有化部署，团队成员带账号协同跑办公任务
- 给 DeepSeek 等模型配一个能交付文件的 agent 外壳

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 读项目资料、整理表格、写周报，交付能继续编辑的 PPT、Word 和 Excel。
> L104:  一句话进去，Aijentra Work 自己规划、动手、验收，出来的是 PPTX / DOCX / XLSX / HTML 文件
> L293: > **公司自用、为客户部署，还是集成到 SaaS？** 商业许可按使用方式约定。个人非商用、学校与公益机构等许可用途免费。企业未投入实际业务时可免费评估最长 30 天；一旦正式使用，即使只在内网，也需商业授权。

## 星数曲线

```mermaid
xychart-beta
    title "CatCatUncle/AijentraWork 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 461 --> 471
    line [464, 462, 464, 467, 468, 469, 470, 470]
```

2026-12-10 464 → 2026-12-21 470（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `538af4f40cd3` · [字段定义](../../DATASET.md)*
