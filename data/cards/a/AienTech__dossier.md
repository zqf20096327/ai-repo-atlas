# AienTech/dossier

⭐ 6,338 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/AienTech/dossier) · [官网](https://dossier.aien.me) · 组织维护

**自托管求职应用：一份档案生成定制简历并跟踪投递**

单用户自托管应用，把职业经历存在一个档案里，针对每个职位描述匹配档案并起草定制简历与求职信（仅用档案中的事实，缺口如实标注），可经聊天迭代修改并导出 PDF；同时提供看板/表格跟踪每份申请从草稿到录用。AI 模型可选本地（Ollama、LM Studio）或托管（OpenAI 兼容 API 等）。支持 Docker、Node.js、CapRover/Coolify/Dokploy 部署，另有 Windows/Linux 桌面包；仅限桌面浏览器、单用户、英文界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定制文档只用档案事实，缺失项显示为 gap 不编造
- AI 模型可选本地 Ollama/LM Studio 或任意 OpenAI 兼容托管 API
- 职位聚合 JSearch/Adzuna/FreeHire/Bundesagentur，按档案评分排序
- MCP 连接器可从 Claude 搜索、评分并保存草稿；文档永不自动发送

## 适用场景

- 用一个档案为每个职位生成定制简历和求职信
- 在自托管服务器上集中跟踪所有求职申请进度
- 本地模型保证简历数据不出自己的机器
- 从 Gmail 收雇主回复并让 AI 起草答复

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L40: - **Track:** a board and a table of every application, the ones you only want to keep track of included (Just track
> L38: - **MCP connector (optional):** use Dossier from Claude, on claude.ai, in the Desktop and mobile apps or in Claude'

## 星数曲线

```mermaid
xychart-beta
    title "AienTech/dossier 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5421 --> 6421
    line [5504, 5517, 5531, 5542, 5556, 5574, 5589, 5611, 5622, 5624, 5630, 5645, 5741, 5849, 5894, 5913, 5944, 5973, 5987, 6005, 6069, 6162, 6214, 6268, 6296, 6315, 6338]
```

2026-11-26 5,504 → 2026-12-25 6,338（+834）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7bae46ba2996` · [字段定义](../../DATASET.md)*
