# foisalislambd/all-ai-provider-list

⭐ 15 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/foisalislambd/all-ai-provider-list) · 个人维护

**759 家 AI/LLM 提供商目录，带 MCP 服务器供 agent 查询**

聚合 759 家 AI/LLM 提供商与 9,409 条 provider–model 条目，收录 API URL、环境变量、模型名称、定价与文档链接，按前沿实验室、推理平台、网关、聚合器等 15 类组织。核心是同名 MCP 服务器（npx 安装），提供 13 个工具：模糊搜索提供商、按模型查服务方、并排比较、生成客户端代码与 .env 配置、活性端点检查等，数据从仓库 main 分支拉取并带离线快照。仓库另附 Python 查询脚本与 WowRouter 单密钥路由器。README 提示端点需对照官方文档确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 759 家提供商、9,409 条 provider–model 条目（2026-12-25 更新）
- MCP 服务器提供 13 个工具：搜索、比较、推荐、端点活性检查等
- 生成 ready-to-run 客户端代码与 .env 配置（openai SDK、LangChain、Vercel AI SDK、LiteLLM）
- 支持 Docker/源码部署与离线快照，无需 API key

## 适用场景

- 为项目挑选符合需求的 OpenAI 兼容 API 提供商
- 让编码 agent 直接查询某模型由哪些提供商提供服务
- 批量整理各提供商的 base URL 与 API key 环境变量
- 比较不同网关的价格与区域托管选项

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # All AI providers
> L3: **759 providers** · 9,409 provider–model entries · API URLs, env vars, and model names in one place.
> L9: ## MCP server

## 星数曲线

```mermaid
xychart-beta
    title "foisalislambd/all-ai-provider-list 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-04 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `03a93e05dedf` · [字段定义](../../DATASET.md)*
