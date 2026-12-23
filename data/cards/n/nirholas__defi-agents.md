# nirholas/defi-agents

⭐ 38 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/nirholas/defi-agents) · [官网](https://sperax.click/docs/) · 个人维护 · 中文 README

**面向 DeFi/加密场景的 44 条多语言 AI agent 提示词 JSON API**

以静态 JSON API 形式提供 44 个 AI agent 定义（system prompt、开场消息、示例问题），覆盖 DeFi、收益、风险、交易、安全、治理等 9 类，翻译为 18 种语言，经 Cloudflare Pages 托管于 sperax.click，读取无需账号或 API key。Agent 仅是提示词，不获取行情数据、不持钱包、不执行交易；数字需另行核验。仓库用 Bun 构建，翻译生成需 OPENAI_API_KEY，许可为专有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个 agent 定义按 9 个类别组织，含系统提示词、开场消息与示例问题
- 18 种语言索引与单 agent 文件，附 JSON Schema 与机器可读 manifest
- 纯静态 HTTP GET 读取，无需账号与 API key，无服务器收集请求数据
- 提供 Claude Code 插件，教编码 agent 按标识符查找 agent

## 适用场景

- 把某个 agent 的 system prompt 装入聊天机器人或自定义 GPT 做收益/风险分析
- 在编码 agent 中通过插件直接按标识符获取 DeFi agent 定义
- 为多语言 DeFi 应用按 locale 拉取对应语言的 agent 文件

## 场景标签

`提示工程` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **DeFi Agents is a static JSON API of 44 ready-made AI agent definitions (system prompt, opening message and example
> L121: A library of 44 AI agent definitions written as JSON, each with a system prompt, an opening message and opening qu
> L16: The agents are prompts, not data feeds: they do not fetch prices, TVL or APYs. Pair them with a real market-data to

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/defi-agents 星数(近 5 点)"
    x-axis ["2026-10-19", "2026-10-23", "2026-11-08", "2026-12-20", "2026-12-23"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-10-19 35 → 2026-12-23 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `921c2d341377` · [字段定义](../../DATASET.md)*
