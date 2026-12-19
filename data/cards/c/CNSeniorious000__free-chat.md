# CNSeniorious000/free-chat

⭐ 192 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/CNSeniorious000/free-chat) · [官网](https://endless-chat.vercel.app) · 个人维护 · 中文 README

**面向终端用户的 LLM 聊天网页界面**

一个 LLM 聊天网页界面，从 anse-app 的 chatgpt-demo 分叉而来，提供部署索引站点。通过环境变量控制站点行为：配置 OpenAI API 密钥、自定义 base URL、temperature 参数、模型 ID（默认 gpt-4o-mini）、站点访问密码、代理设置等。另含 token 计数相关配置（tiktoken/cl100k 资源 CDN 地址），部署说明指向原仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过环境变量配置 API 密钥、base URL、模型与温度等站点行为
- 支持站点密码访问控制与代理设置
- 提供 token 计数资源（cl100k_base.json/tiktoken wasm）的 CDN 可配置项
- main/endless/promplate-demo 三个分支，含基于 token 的消息列表裁剪分支

## 适用场景

- 自建一个网页版 LLM 聊天站点
- 通过自定义 OPENAI_API_BASE_URL 接入兼容 OpenAI 格式的接口
- 部署带访问密码的公开聊天服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: > Forked from chatgpt-demo. Find deployment instructions in the original repository.
> L19: |`OPENAI_API_KEY`|Your API Key for OpenAI.|`null`|

## 星数曲线

```mermaid
xychart-beta
    title "CNSeniorious000/free-chat 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-14", "2026-12-19"]
    y-axis "stars" 190 --> 193
    line [192, 191, 192, 192]
```

2026-11-20 192 → 2026-12-19 192（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `551cf5b73626` · [字段定义](../../DATASET.md)*
