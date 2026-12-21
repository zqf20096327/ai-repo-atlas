# Token173/doc-token173-api

⭐ 30 · 推送 2026-12-17 · [GitHub](https://github.com/Token173/doc-token173-api) · [官网](https://token173.net) · 组织维护 · 中文 README

**Token173 API 中转平台的接入文档镜像：配置教程与模型 ID 对照**

docs.token173.net 的 GitHub 镜像，是 Token173.net 中转 API 聚合平台的使用文档，本身不包含代码。内容覆盖注册与令牌创建步骤、OpenAI/Anthropic/Google 三种协议的 Base URL 对照表、文本/图像/视频模型 ID 清单、curl 快速验证命令、常见客户端配置表、计费规则与 404/401 等常见问题排查；docs/ 目录下按接口提供可直接导入 Postman 或 Apifox 的 OpenAPI 描述文件。面向该平台用户及接入各客户端的开发者。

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

- OpenAI 兼容、Anthropic、Google 原生三种协议的 Base URL 对照表
- 文本/图像/视频模型 ID 清单与接入说明
- docs/ 目录提供可导入 Postman/Apifox 的 OpenAPI 描述
- Cherry Studio、Claude Code、Cursor 等客户端配置指引

## 适用场景

- 在中转平台获取多模型 API 访问并完成客户端配置
- 排查接入时的 404/401 与模型名报错
- 将中转端点作为上游渠道填入网关或自动化平台

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: docs.token173.net 的 GitHub 镜像。线上文档站：https://docs.token173.net
> L15: |OpenAI 兼容（GPT / Gemini / Grok / 国产模型）|`https://token173.net/v1`|必须带 `/v1`|
> L16: |Anthropic 协议（Claude / Claude Code）|`https://token173.net`|不要带 `/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "Token173/doc-token173-api 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-15", "2026-12-21"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-22 29 → 2026-12-21 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f9d328ff80f7` · [字段定义](../../DATASET.md)*
