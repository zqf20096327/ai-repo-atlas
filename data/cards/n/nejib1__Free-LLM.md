# nejib1/Free-LLM

⭐ 1,301 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/nejib1/Free-LLM) · [官网](https://free-llm.com) · 个人维护 · 中文 README

**面向开发者追踪免费 LLM API 的清单，附本地路由器**

该仓库每日核验并汇总 80 家服务商的 470+ 免费模型入口，标注注册门槛（是否需卡/手机/邮箱）与速率限制，数据每晚从 free-llm.com 数据库重建，含免费额度变更日志、状态页与 JSON feed。附带的 Free-LLM Router 在本机把多个免费 key 聚合为一个 OpenAI/Anthropic 兼容地址，请求按可用性 failover，key 加密本地存储，提供一键配置 Claude Code/Codex/Cursor/OpenCode 的命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 家服务商、470+ 免费模型的每日核验清单与变更日志
- 标注各免费方案的注册门槛与速率限制
- Free-LLM Router 聚合多 key 为单一兼容端点并 failover
- 提供 JSON feed、Agent Skill 与 15 个框架的接入示例

## 适用场景

- 为项目寻找无需信用卡的免费 LLM API
- 把 Claude Code、Cursor 等编码工具切到免费模型
- 在多个小额度免费 key 间自动切换避免 429

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L1: Free-LLM — Every Free LLM API in One Place
> L20: Free LLM APIs come and go every week: a model is retired, a free tier starts asking for a card, a trial quietly end
> L94: Every provider above gives a *small* free plan, each with its own key and limits. The router stacks them: your app 

## 星数曲线

```mermaid
xychart-beta
    title "nejib1/Free-LLM 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1034 --> 1325
    line [1058, 1068, 1073, 1081, 1087, 1099, 1117, 1143, 1155, 1165, 1176, 1192, 1202, 1222, 1230, 1244, 1251, 1257, 1289, 1301]
```

2026-11-19 1,058 → 2026-12-12 1,301（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e97c3443cce0` · [字段定义](../../DATASET.md)*
