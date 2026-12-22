# Hikhakk/genmedia-mcp

⭐ 109 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Hikhakk/genmedia-mcp) · [官网](https://docs.higgsfield.ai/docs) · 个人维护

**本地 MCP 服务器：让 MCP 客户端调用 Higgsfield 等图像视频生成 API**

本地运行的 Model Context Protocol 服务器，将 Higgsfield 官方 API（85 个模型）、fliq（24 个模型）及可选的 Higgsfield 网页后端（34 个模型）封装为统一的类型化工具接口，供 Claude Desktop、Claude Code、Cursor 等 MCP 客户端调用。提供模型目录查询、参数校验、成本估算、幂等提交、webhook 回调、Soul 角色训练等工具。状态为 alpha，两条 API 路径均未经本项目对线上 API 实测；网页后端为逆向工程实现，默认关闭且可能违反服务条款。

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

- 85 个 Higgsfield 类型化模型目录，含参数枚举、范围与默认值
- estimate_cost/recommend_model/validate_params 等零消耗工具
- 幂等键、退避重试与熔断器的提交可靠性机制
- webhook 回调（Standard Webhooks 签名）与批量并发提交

## 适用场景

- 在 Claude Desktop 里对话式生成图像和视频
- 用脚本批量提交多模型生成任务并统一收结果
- 生成前免费估算积分消耗并校验参数

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A local-first Model Context Protocol server for generative image and video APIs, behind one typed tool surface that 
> L20: - **One tool surface across providers.** The same `generate_image` / `generate_video` / `subscribe` calls work for 
> L10: > **Status: alpha.**

## 星数曲线

```mermaid
xychart-beta
    title "Hikhakk/genmedia-mcp 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 108 --> 112
    line [111, 110, 109, 109]
```

2026-12-05 111 → 2026-12-22 109（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fcba1d0037c4` · [字段定义](../../DATASET.md)*
