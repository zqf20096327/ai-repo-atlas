# Token173/doc-token173-api

⭐ 30 · 推送 2026-12-31 · [GitHub](https://github.com/Token173/doc-token173-api) · [官网](https://token173.github.io/models/) · 组织维护 · 中文 README

**Token173 API 中转站的接入配置文档仓库**

token173.net API 中转站的文档 GitHub 镜像，提供三步接入流程、三种协议的 Base URL 对照（OpenAI 兼容 /v1、Anthropic 不带 /v1、Google 原生 /v1beta）、文本/图像/视频模型 ID 对照表、curl 快速验证命令与计费规则（2 元=1 美元额度、注册赠 0.2 美元、失败请求不扣费）。docs/ 下按接口分文件提供 OpenAPI 描述，可导入 Postman 或 Apifox。面向需要通过该中转站调用各模型的用户。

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

- 三种协议 Base URL 对照表与常见 404/401 排查
- 文本/图像/视频模型 ID 对照表及 curl 快速验证命令
- docs/ 下 OpenAPI 描述文件可导入 Postman/Apifox
- 列出 Cherry Studio、Claude Code、Dify 等 10 类客户端的关键配置

## 适用场景

- 配置客户端通过该中转站调用 Claude/GPT/Gemini 等模型
- 查询该中转站支持的模型 ID 与计费规则
- 将接口描述导入 Postman/Apifox 调试

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: docs.token173.net 的 GitHub 镜像。线上文档站：<https://docs.token173.net>
> L15: |OpenAI 兼容（GPT / Gemini / Grok / 国产模型）|`https://token173.net/v1`|必须带 `/v1`|
> L16: |Anthropic 协议（Claude / Claude Code）|`https://token173.net`|不要带 `/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "Token173/doc-token173-api 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-15", "2027-01-01"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-02 29 → 2027-01-01 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `46cd42825835` · [字段定义](../../DATASET.md)*
