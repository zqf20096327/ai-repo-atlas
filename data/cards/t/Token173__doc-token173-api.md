# Token173/doc-token173-api

⭐ 30 · 推送 2026-12-24 · [GitHub](https://github.com/Token173/doc-token173-api) · [官网](https://token173.net) · 组织维护 · 中文 README

**Token173 中转 API 平台的接入配置教程文档**

docs.token173.net 的 GitHub 镜像，是 Token173.net 中转 API 聚合平台的接入文档。内容覆盖三步注册接入流程、OpenAI/Anthropic/Google 原生三种协议的 Base URL 对照表、文本/图像/视频模型 ID 清单、curl 快速验证命令、常见客户端配置表、计费规则（充值比例 2 元=1 美元、注册赠 0.2 美元）与 404/401 等常见问题解答。docs/ 目录下按接口分文件提供 OpenAPI 描述，可导入 Postman 或 Apifox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Google 三种协议的 Base URL 对照表
- 文本、图像、视频模型的模型 ID 清单
- docs/ 目录提供可导入 Postman/Apifox 的 OpenAPI 描述
- 支持 Claude Code、Cherry Studio、Cursor 等 10 类客户端的配置说明

## 适用场景

- 为客户端或 IDE 插件配置中转 API 的 Base URL 和令牌
- 查询可调用的文本/图像/视频模型 ID
- 排查调用中转接口时的 404/401 报错

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: docs.token173.net 的 GitHub 镜像。线上文档站：https://docs.token173.net
> L15: |OpenAI 兼容（GPT / Gemini / Grok / 国产模型）|`https://token173.net/v1`|必须带 `/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "Token173/doc-token173-api 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-24"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-25 29 → 2026-12-24 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4fe58d8d3213` · [字段定义](../../DATASET.md)*
