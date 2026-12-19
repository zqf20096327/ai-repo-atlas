# modelgo/dsh-modelgo-provider

⭐ 5 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**DSH 插件：一个 key 把 ModelGo 聊天模型接入模型选择器**

面向 DeepSeek Harness (DSH) 的 ModelGo 模型提供插件：安装并填入 mgk_ 开头的 API key 后，在 DSH 模型选择器中新增 ModelGo 分组，模型列表经 GET /v1/models 按站点读取并缓存 10 分钟。用户可勾选/重命名选择器展示的模型、运行不调用模型的自检（检查版本、网络、key、协议、图像工具）、在会话中用文本生成图像（默认关闭、按张计费、水印保留）。Claude 模型走 /v1/messages，其他聊天模型走 /v1/chat/completions，协议原样透传不翻译；key 仅存于 DSH 凭据库。不提供 embedding、视频与音频模型。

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

- 一个 key 将 ModelGo 聊天模型加入 DSH 模型选择器，无需重启
- 一键自检覆盖 DSH 版本、网络、key、模型列表、协议与图像工具
- 模型按站点提供的协议调用：Anthropic Messages / OpenAI Chat Completions 原样透传
- 可选图像工具：文本生成图片，保存到本机 plugin-data 目录

## 适用场景

- 在 DSH 会话中切换使用 ModelGo 分组下的聊天模型
- 精简模型选择器，只勾选和重命名自己常用的模型
- 排查模型不可用原因时运行自检定位是 key、网络还是协议问题
- 在对话中用文本生成图片并自动保存到本地

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L13: ModelGo model provider for DeepSeek Harness (dsh): adds ModelGo models to the DSH model picker. Install it, paste a
> L95: - **Each model uses the protocol the site offers for it.** Claude models go to `/v1/messages`; other chat models go

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-19 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `720933840259` · [字段定义](../../DATASET.md)*
