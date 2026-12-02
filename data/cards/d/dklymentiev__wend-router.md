# dklymentiev/wend-router

⭐ 3 · Go · MIT · 推送 2026-11-24 · [GitHub](https://github.com/dklymentiev/wend-router) · 个人维护

**本地 LLM 路由器：一个端点聚合多家供应商，带故障转移**

以单个 Go 二进制运行的本地 LLM 路由器，在多家 LLM 供应商前提供 OpenAI 与 Anthropic 兼容端点；通过探测模型、测试电池与配额学习选择可用模型，供应商失败或配额耗尽时自动切换，免费层优先、付费模型需成本上限。内置仪表盘管理密钥、配置 profile，并提供隐私过滤器在请求离开前替换敏感词。面向使用 AI agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容单一本地端点，多供应商故障转移
- 探测与测试电池测量模型能力，按 profile（auto/fast/tools/vision/private 等）路由
- 本地隐私过滤器：敏感名称与邮箱/卡号/IP 等按类型替换为占位符
- 内置仪表盘：密钥管理、profile 配置、请求流水查看

## 适用场景

- 让 Claude Code 等 agent 免费运行在多供应商故障转移之上
- 在免费层配额耗尽时自动切换到其他可用模型
- 对外部模型隐藏公司名、主机名等敏感词后再发送请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A free LLM router: one local endpoint, OpenAI- and Anthropic-compatible, in
> L4: front of many LLM providers. It keeps the models measured, sends each request
> L10: Single Go binary, no dependencies, a dashboard built in.
> L55: Open http://127.0.0.1:8888/dashboard. Add provider keys on the **Providers**

## 星数曲线

```mermaid
xychart-beta
    title "dklymentiev/wend-router 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2f426bafaf15` · [字段定义](../../DATASET.md)*
