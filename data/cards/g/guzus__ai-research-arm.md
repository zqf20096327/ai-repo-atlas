# guzus/ai-research-arm

⭐ 16 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/guzus/ai-research-arm) · [官网](https://ara.guzus.xyz) · 个人维护 · 中文 README

**自运行的 AI 新闻情报流水线：多源 agent 采集并生成日报、头版与 wiki**

由 32 个 GitHub Actions 工作流编排的自动化管道：LLM agent 定时读取 Twitter/X、RSS、Hacker News、Reddit、Bluesky、arXiv、YouTube 等来源，按日合成摘要并渲染报纸头版、维护模型发布时间线与累积式 wiki，按需生成带引用的长文。发布走 PR 门槛：agent 输出需通过 output contracts（产物存在、diff 范围受控），编辑性 PR 自动合并，方法学变更由人工审核。完整运行需自备各来源凭据与基础设施；仓库内含样例数据，dashboard 可本地构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个 GitHub Actions 工作流覆盖采集/合成/发布/自审四阶段
- output contracts 与 fail-closed 发布：agent 需证明产物变更且范围受控
- 单一 SSOT 文件（data/agent-backends.json）定义各 lane 的模型路由与回退链
- 模型时间线与 wiki 采用 CRUD 追加式存储，schema 随 PR 校验

## 适用场景

- 自动跟踪 AI 领域多平台动态并生成每日摘要
- 维护一份持续累积的 AI 领域实体/概念 wiki
- 对推文或选题自动核验一手来源并产出带引用文章

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The AI newspaper that writes itself.** Every few hours, a fleet of LLM agents
> L41: |🗞️ **Front page** — the day's digest as a newspaper|after a successful daily digest|/frontpage|`research/front-pag
> L42: |📰 **Daily digest** — all-source synthesis, with TTS audio|daily 00:00|/today|`research/digest/`|

## 星数曲线

```mermaid
xychart-beta
    title "guzus/ai-research-arm 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-15", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-01 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `68a5fbef496d` · [字段定义](../../DATASET.md)*
