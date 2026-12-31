# mrmps/classifier-dev

⭐ 445 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mrmps/classifier-dev) · [官网](https://classifier.dev) · 个人维护

**HTTP 直调的零样本文本分类服务：免 API key 免注册**

以 Cloudflare Worker 部署的零样文本分类服务，配套 CLI（classify 命令）与 MCP server，可对文本、媒体、文档打标签，并对 agent 会话轨迹提问。默认走 TypeSafe 的 Jev 决策模型（~150ms，返回校准概率），LLM 链作为上游不可用时的后备；批量一次请求可含上千条输入。标准 Fast 文本分类免费，付费功能需设置 CLASSIFY_API_KEY；证据服务可自托管（uvicorn 后端 + wrangler 部署）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、Node/Python/Go 客户端与 MCP server 多形态接入
- Jev 决策模型单请求批量上千条输入，LLM 链兜底
- 低于置信度阈值时用推理模型重问并标记 escalated
- 实现 feedback.now 协议接收结构化 agent 反馈

## 适用场景

- 不用注册账号就对文本做零样本分类打标
- 对照片、合同文档等文件做标签判断
- 让 AI agent 通过 MCP 或 HTTP 接口调用分类能力
- 自托管整套分类后端与证据服务

## 场景标签

 · 领域:LLM 基础设施/分类 API

## 证据(README 行号)

> L3: Use `classifier-auto` (the default) to label text, media and documents or
> L169: Both tiers answer from TypeSafe's Jev, a decision
> L170: model rather than a language model: it takes a state and typed questions and

## 星数曲线

```mermaid
xychart-beta
    title "mrmps/classifier-dev 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 439 --> 446
    line [440, 441, 442, 443, 444, 445, 445]
```

2026-12-02 440 → 2026-12-31 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `602035b02655` · [字段定义](../../DATASET.md)*
