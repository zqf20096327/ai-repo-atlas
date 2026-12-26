# liuxiaomingskm/AI-Privacy-Guardrail

⭐ 99 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/liuxiaomingskm/AI-Privacy-Guardrail) · 个人维护

**给 AI 提问前脱敏个人信息与密钥、回复后本地还原的浏览器工具**

一个在浏览器中运行的文本脱敏工具：向 AI 提交前将邮箱、电话、IP、API 密钥、信用卡、SSN 及自定义词条替换为带编号的一致占位符，使模型仍能区分实体；将 AI 回复粘回即可本地还原真实值。检测基于正则加校验（Luhn 卡号校验、IP 八位组校验），检测器按优先级认领字符以避免重叠误切。单 HTML 页面运行，无后端、无网络请求，引擎另以无依赖 JS 模块形式供浏览器与 Node 调用，含 node --test 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一致编号占位符（[EMAIL_1]/[IP_1]）保持实体可推理，回复粘回即本地还原
- 检测覆盖 sk- 类密钥、AWS/Google/GitHub/Slack/Stripe 等密钥、JWT、PEM 私钥、信用卡（Luhn 校验）、SSN、IP、邮箱、电话与自定义词条
- 单 HTML 页面零构建零安装，文本不出浏览器、离线可用
- src/guardrail.js 为无依赖纯函数模块，可在 window.Guardrail 与 Node 中复用，支持自定义检测器

## 适用场景

- 向 ChatGPT/Claude 等提交工单或日志前隐藏客户邮箱、电话与内网 IP
- 防止 sk- 开头的 API 密钥、Bearer token 被粘贴进聊天框
- 把人名、项目代号等无法模式匹配的信息加为自定义词条后再提问

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: **Stop leaking customer data, API keys and internal hosts into ChatGPT, Claude and Gemini — without making the AI's
> L29:  🔒 Nothing leaves the tab
> L39:  One HTML page, no build step, no <code>npm install</code>. The engine is also a reusable JS module.

## 星数曲线

```mermaid
xychart-beta
    title "liuxiaomingskm/AI-Privacy-Guardrail 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 98 --> 100
    line [99, 99]
```

2026-12-21 99 → 2026-12-26 99（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5b95c54b184b` · [字段定义](../../DATASET.md)*
