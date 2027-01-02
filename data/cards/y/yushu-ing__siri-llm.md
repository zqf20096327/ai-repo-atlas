# yushu-ing/siri-llm

⭐ 5 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yushu-ing/siri-llm) · 个人维护 · 中文 README

**让 iOS 用户把 Siri 问答/画图改接自定义大模型的代理脚本**

一套在 Surge、Shadowrocket、Loon、Quantumult X、Stash 中以模块/插件/覆写形式加载的脚本，通过 MITM 拦截把 Siri 的通用问答、画图、写作工具「撰写」与视觉智能请求改写为用户自定义大模型的调用，无需自建服务器；每项功能可单独开关，模型、密钥、提示词在网页设置面板或模块参数中配置。安装依赖对应代理工具的版本要求（如 Shadowrocket 2.2.78+），部分平台功能未经真机验证。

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

- MITM 改写 Siri 问答、画图、撰写与视觉智能请求，无需服务器
- 支持 Grok、Claude、GPT、Gemini、DeepSeek 及 OpenAI 兼容/Claude 格式中转，可自定义服务商
- Surge/Shadowrocket/Loon/QX/Stash 五种代理工具通用模块
- 每项功能可单独开关，关闭项回退到原千问服务

## 适用场景

- 在 iPhone 上用自己的大模型 API 替换 Siri 的问答与画图
- 通过已有代理工具（如 Surge/Loon）直接加载，无需额外服务器
- 按需开关 Siri 各项智能功能并自定义提示词

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Surge、Shadowrocket、Loon、Quantumult X、Stash 通用：把 Siri 的通用问答和画图改成用你自己的大模型，不需要服务器。
> L16: 支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式的中转，还能添加自己的服务商。

## 星数曲线

```mermaid
xychart-beta
    title "yushu-ing/siri-llm 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `966f5d0310f0` · [字段定义](../../DATASET.md)*
