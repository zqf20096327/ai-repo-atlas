# nejib1/Free-LLM

⭐ 1,520 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**免费 LLM API 目录与路由器：聚合 94 家免费渠道供开发者使用**

仓库由三部分组成：一是每日从 free-llm.com 数据库重建的免费 LLM API 提供商目录，记录 94 家提供商、580+ 免费模型及各自限制、是否需要绑卡，并每日逐家检测可用性、用 changelog 记录免费层变动；二是 Free-LLM Router，在本机暴露一个 OpenAI/Anthropic 兼容端点，聚合多个免费 key 并在配额用尽时切换到下一家；三是 JSON 数据源、Agent Skill 与 15 个框架接入示例、10 个单文件示例应用。面向想免费用 LLM API 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 94 家免费提供商、580+ 免费模型，标注限制、绑卡/手机/邮箱要求
- 每日自动重建目录并对每家提供商做在线检测（STATUS.md）
- Free-LLM Router：单一 OpenAI/Anthropic 兼容端点 + 故障转移，本地运行、key 加密存储
- 提供 JSON 数据源、Agent Skill、15 个框架接入示例与 10 个示例应用

## 适用场景

- 为个人项目找不需要绑卡的免费 LLM API
- 把 Claude Code / Codex / Cursor 等编码助手接到免费模型上
- 把多个小额免费额度聚合成一个高可用端点
- 在本机本地运行模型实现不限量私有使用

## 场景标签

`模型网关` `编码 Agent` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L23: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L97: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 
> L28: - 🔁 **Never hit a wall**: the Free-LLM Router stacks all your free keys behind one address

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1193 --> 1549
    line [1222, 1230, 1244, 1251, 1257, 1289, 1301, 1309, 1315, 1325, 1341, 1347, 1356, 1358, 1364, 1391, 1415, 1429, 1439, 1449, 1456, 1462, 1474, 1499, 1510, 1520, 1520]
```

2026-12-04 1,222 → 2027-01-02 1,520（+298）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `43162807526d` · [字段定义](../../DATASET.md)*
