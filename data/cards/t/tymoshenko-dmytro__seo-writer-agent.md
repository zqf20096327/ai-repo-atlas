# tymoshenko-dmytro/seo-writer-agent

⭐ 3 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/tymoshenko-dmytro/seo-writer-agent) · 个人维护

**自托管 AI SEO agent：为 WordPress 生成经事实核查的文章**

一个自托管的多角色 agent，把 SEO 专员、文案、设计师、编辑、发布者五类工作合并：从真实搜索数据选关键词、撰写附来源链接的文章、生成图表与封面、三个模型交叉评审，最后以草稿或正式帖发送到 WordPress。每个修改可回滚，涉及事实的改动需人工确认。Docker 部署，可经浏览器 Studio 或 Claude Code/Codex 命令操作；需配置七个服务的 API key，每次调用的费用计入成本台账。定位为单团队自用，无账号体系。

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

- 五角色流水线：关键词研究、写作、图表封面、三模型评审、WordPress 发布
- 每条事实附来源链接，研究未证实的表述不写入文章
- 每个修改生成可回滚版本，事实类改动等待人工决策
- 逐次调用的成本台账，支持按文章/阶段/CSV 汇总

## 适用场景

- 为企业博客批量产出带来源的 SEO 文章
- 发布前人工把关事实修改与图片替换
- 通过 Claude Code/Codex 在命令行安装与运营内容流水线
- 追踪每篇文章的模型、检索与截图调用成本

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: and someone to publish it. SEO Writer Agent does the work of all five. Give it a topic, and you get
> L15: an SEO-optimized article for your WordPress: researched, with a source for every fact, charts and
> L71: docker compose up --build

## 星数曲线

```mermaid
xychart-beta
    title "tymoshenko-dmytro/seo-writer-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `94752265d32e` · [字段定义](../../DATASET.md)*
