# AIPMAndy/Andy-Writing-Skill

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AIPMAndy/Andy-Writing-Skill) · [官网](https://github.com/AIPMAndy/Andy-Writing-Skill) · 个人维护 · 中文 README

**给内容创作者的 AI 写作技能路由器，按平台自动调度写作流水线**

以 Python CLI 与 SKILL.md Agent 入口两种方式提供写作技能调度：识别用户需求所属平台与任务（Threads、X 长文、公众号、小红书、口播稿、商业文案等），路由到 19 个场景之一并按需叠加信息密度、去 AI 味、风险检查等模块。路由与提示词合成完全离线，零第三方依赖；配置兼容 OpenAI Chat Completions 的 HTTPS 服务后可调用模型生成文案。整合 16 个自有与 5 个外部 Skill，其中公众号两项以固定版本快照内置并校验哈希，其余保持来源链接；不自动下载或执行远程代码，输出需人工事实审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单入口路由 19 个写作场景，支持模块叠加组合
- 离线可用：分类与提示词合成无需 API、零 Python 依赖
- 可选接入 OpenAI Chat Completions 兼容服务生成文案
- 外部 Skill 保留来源与许可，公众号原版以固定快照内置并做哈希校验

## 适用场景

- 为公众号、小红书、Threads 等平台批量产出选题与文案初稿
- 公众号商单流程中核实品牌 Brief、报价与合规标识
- 在 Claude Code / Codex 会话中直接对话调用写作技能
- 本地检查稿件中的硬性文字错误与平台违规风险

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **一个入口，智能调度 AI 写作技能。**
> L232: Andy Writing Skill is a source-aware writing orchestrator and optional LLM-powered CLI. It classifies social, long

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/Andy-Writing-Skill 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7799ea27ec2c` · [字段定义](../../DATASET.md)*
