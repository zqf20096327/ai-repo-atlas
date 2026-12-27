# PerryLink/dsh-score

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-score) · [官网](https://www.npmjs.com/package/dsh-score) · 组织维护 · 中文 README

**为 DeepSeek Harness 插件输出带证据链接的五维质量评分卡**

面向 DeepSeek Harness 的本地五维质量评分器：输入 GitHub 仓库或 npm 包名，仅通过只读 gh api、npm view 与可选 test_drive 域采证，对安装成功率、维护、文档、安全、合规五个维度加权计分（默认权重 25/20/20/20/15），输出带时间戳与来源链接的结构化评分卡及 JSON/Markdown 排行榜；证据缺失维度记 no-evidence 并剔出加权分母。提供模型工具、斜杠命令、后台批量任务与徽章生成四种入口，评分卡可持久化到 storage 域（缺省时降级为内存返回）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五维加权评分，每条证据含 source、脱敏 detail 与 observedAt，可追溯
- 无证据维度记 no-evidence（0 分且不计入加权分母），不做估算
- 批量评分生成 JSON 与 Markdown 排行榜快照（lb_...）
- score_badge 生成 shields.io 徽章与五维 JSON

## 适用场景

- 发布前为 DeepSeek Harness 插件生成可追溯的质量评分卡
- 批量给多个仓库/npm 包打分并产出排行榜
- 为项目 README 嵌入评分徽章

## 场景标签

 · 领域:开发者工具/软件质量评估

## 证据(README 行号)

> L17: `dsh-score` 是面向 DeepSeek Harness 的本地五维质量评分器：输入任意 GitHub 仓库或 npm 包名，仅通过只读 `gh api`、`npm view` 与可选 `test_drive` 域采证，输
> L21: 1. 在 DeepSeek Harness 中安装 `dsh-score`：
> L59: |`score`|模型工具|对单个 GitHub 仓库或 npm 包执行五维评分；支持 `refresh: true` 与 `background: true`|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-score 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-21", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c4af5081573e` · [字段定义](../../DATASET.md)*
