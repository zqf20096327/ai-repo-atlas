# kuku-momo/pojia-pojia

⭐ 10 · HTML · 推送 2026-12-06 · [GitHub](https://github.com/kuku-momo/pojia-pojia) · [官网](https://kuku-momo.github.io/ai-relay/) · 个人维护 · 中文 README

**为开发者提供多模型统一 base_url 的 API 中转站**

README 描述一个托管式 API 中转站服务：把 GPT、Claude、Gemini、Grok、DeepSeek 等模型收进同一个 OpenAI 协议兼容接口，用户注册后获取一份密钥和一个 base_url，接入任意兼容客户端或 SDK，无需改业务代码。功能面包括流式 SSE、function calling、多模态输入、按量计费、密钥集中吊销与多线路切换。另提供 Windows 桌面客户端 TT助手，以及注入各客户端的策略控制台。README 宣称的『破甲』用法面向逆向破解类指令场景；服务按用量计费，非本地部署软件。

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

- 一个 base_url 接入多家模型，兼容 OpenAI 协议
- 支持流式 SSE、function calling、多模态输入
- 提供密钥集中管理与单独吊销、按量计费
- 提供 Windows 桌面客户端 TT助手

## 适用场景

- 用一个密钥在多设备接入多家模型
- 不改动业务代码切换模型
- 团队共用一份按量计费额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: 把 GPT、Claude、Gemini、Grok、DeepSeek 这些模型收进**同一个接口**。你拿一串密钥、填一个地址，任何支持 OpenAI 协议的客户端立刻能用。
> L97: |**兼容 OpenAI 协议**|base_url 指过来就行，OpenAI SDK、开源客户端、插件、脚本全都能直接用，业务代码一行不用改|

## 星数曲线

```mermaid
xychart-beta
    title "kuku-momo/pojia-pojia 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 11
    line [3, 4, 6, 8, 9, 10, 10]
```

2026-12-07 3 → 2026-12-28 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b348e0c433f3` · [字段定义](../../DATASET.md)*
