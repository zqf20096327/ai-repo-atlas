# AthenaKnovesp/Siri-LLM

⭐ 4 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AthenaKnovesp/Siri-LLM) · 个人维护 · 中文 README

**让 iPhone Siri 对话/绘图/写作/识图可自选大模型的代理脚本**

一套运行在 Surge、Loon、Quantumult X、Stash 等手机代理工具中的脚本，通过 MITM 与重写接管 Siri 的请求，为对话、绘图、写作和识图四类任务分别分配模型。支持填入 API Key 或中转地址接入多家服务商，QX 下可绑定 ChatGPT 账号使用订阅额度。内置网页配置面板，提供连接测试、任务分配、请求诊断与用量查看。需在代理工具中开启 MITM 并信任证书；模型调用可能消耗套餐额度或产生费用，官方声明仅供学习交流。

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

- 为 Siri 的对话、绘图、写作、识图分别配置不同模型
- QX 下可绑定 ChatGPT 账号使用订阅额度（OAuth 本机后端）
- 内置网页面板：供应商配置、连接测试、请求统计与诊断
- 以订阅/模块/插件/覆写形式分发，无需自建服务器

## 适用场景

- 给 Siri 的对话和识图换成自定义的大模型服务
- 用 ChatGPT 订阅额度驱动 Siri 的问答与绘图
- 在面板里核对每次 Siri 请求实际使用的模型和耗时

## 场景标签

`AI 助手` `聊天机器人` `图像生成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L9: Siri-LLM 让你为 Siri 对话、绘图、写作和识图分别选择模型。脚本在手机的代理工具里运行，无需自建服务器。适用于已启用千问扩展的 Apple 智能设备。
> L11: 支持 Grok、Claude、GPT、Gemini、DeepSeek 和自定义服务商。Quantumult X（QX）还可绑定符合条件的 ChatGPT 账号。**模型调用和测试可能消耗套餐额度或产生费用。**

## 星数曲线

```mermaid
xychart-beta
    title "AthenaKnovesp/Siri-LLM 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d0c03711d052` · [字段定义](../../DATASET.md)*
