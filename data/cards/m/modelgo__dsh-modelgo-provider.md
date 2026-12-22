# modelgo/dsh-modelgo-provider

⭐ 754 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**把 ModelGo 模型接入 DeepSeek Harness 的插件**

DeepSeek Harness (DSH) 的 ModelGo 模型提供方插件：安装后填入 mgk_ 开头的 API key，即可在 DSH 模型选择器中出现 ModelGo 分组。插件本地运行、只做路由，按站点发布的协议直连（Claude 走 Anthropic Messages，其他走 OpenAI Chat Completions），不改写内容。支持按厂商分组管理模型显示、自检诊断、对话内图片生成（默认关闭、按张计费）。要求 DSH 0.2.1–0.3.x，不支持 embedding/视频/音频模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 填 key 后自动通过 GET /v1/models 拉取模型列表，缓存 10 分钟
- 按站点发布的协议直连，不翻译协议、不替换所选模型
- Self-check 标签页诊断 DSH 版本/网络/key/协议，不调用模型
- 图片生成工具本地保存文件，key 存于 DSH credential store

## 适用场景

- 在 DSH 对话中选择器里使用 ModelGo 的聊天模型
- 统一一个 key 访问多厂商模型（含 Claude 与 OpenAI 协议）
- 排查某模型在 DSH 中不可用的原因
- 在对话中直接生成并保存图片

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: ModelGo model provider for DeepSeek Harness (dsh): adds ModelGo models to the DSH model picker. Install it, paste a
> L94: - **Models come from the site.** The list is read from `GET /v1/models` with your key, so by default you see every 
> L95: - **Each model uses the protocol the site offers for it.** Claude models go to `/v1/messages`; other chat models go

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 828
    line [5, 425, 616, 754]
```

2026-12-18 5 → 2026-12-22 754（+749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3ac8cb959e2` · [字段定义](../../DATASET.md)*
