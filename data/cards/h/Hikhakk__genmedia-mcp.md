# Hikhakk/genmedia-mcp

⭐ 111 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Hikhakk/genmedia-mcp) · [官网](https://docs.higgsfield.ai/docs) · 个人维护

**连接 Higgsfield AI API 的本地 MCP 服务器，供 MCP 客户端生成图像与视频**

本地运行的 Model Context Protocol 服务器，封装 Higgsfield AI 官方 API 的 85 个图像与视频生成模型，覆盖参数校验、成本估算、模型推荐、批量提交、任务轮询与取消等工具，任一 MCP 客户端（Claude Desktop、Claude Code、Cursor 等）可调用。提供幂等键防重复扣费、类型化错误与结构化输出、webhook 回调接收。另有默认关闭的实验性 web 后端，经逆向工程接入消费端应用的 34 个模型，作者声明该路径会随会话轮换失效且可能违反服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 85 个官方 API 模型的类型化工具封装，含参数枚举/范围/默认值校验
- estimate_cost/recommend_model/validate_params 可在不消耗生成额度的情况下工作
- 幂等键、退避重试与断路器防止重复扣费
- webhook 回调支持 Standard Webhooks 签名校验与去重

## 适用场景

- 在 Claude Desktop 或 Cursor 里调用文生图、文生视频模型
- 提交前估算 credits 成本并校验参数
- 批量并发提交多个图像/视频生成任务并统一等待结果
- 训练和管理 Soul ID 数字人角色用于生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A local-first Model Context Protocol server for Higgsfield AI.
> L5: Soul character training, webhooks, cost estimates and preset catalogs sit behind the same typed tool surface, which 

## 星数曲线

```mermaid
xychart-beta
    title "Hikhakk/genmedia-mcp 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-12-05 111 → 2026-12-07 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f975e4ed6ed9` · [字段定义](../../DATASET.md)*
