# jeanzxiang-xjz/my-cfo-agent

⭐ 110 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jeanzxiang-xjz/my-cfo-agent) · [官网](https://www.jeanzcfo.cn/) · 个人维护 · 中文 README

**自托管多用户私人财务 Agent：截图自动入账并回答提问**

通过 iPhone 快捷指令把支付账单截图直传服务端，经本地 OCR 与规则解析写入每人独立的 SQLite 账本，并提供 Web 界面展示消费统计、现金流趋势与预算进度，支持基于真实账本数据的 LLM 对话问答。OCR 默认 RapidOCR 本机 CPU 推理，分类由本地规则、商户记忆与 DeepSeek 补全组成；支持多用户注册、幂等去重、证据回溯。Demo 模式零配置可试玩，正式使用需 macOS/Linux、Python 3.10+、Node.js 与 DeepSeek API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 快捷指令截图 HTTPS 直传，OCR 与规则解析自动入账
- 默认 RapidOCR 本机 CPU 离线推理，零调用费，可切换 macOS Vision 或阿里云 OCR
- 每人独立 SQLite 账本物理隔离，交易保留原始截图与 OCR 全文可回溯
- 对话基于裁剪后的账本上下文，DeepSeek 回答绑定真实数据

## 适用场景

- 支付后点一下快捷指令，账单自动记入个人账本
- 用自然语言向账本提问本月支出与消费习惯变化
- 在自己服务器上部署一套多用户记账与财务分析服务
- 需要数据不出服务器、本地完成 OCR 的隐私敏感记账

## 场景标签

`OCR` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: 一个自托管（Self-hosted）、支持多用户的私人财务 CFO Agent：
> L10: iPhone 快捷指令把账单截图直传服务端 → OCR 与规则解析 → 每人一个 SQLite 账本 → Web 财务大脑 + LLM 对话。
> L53: |💬|**可对话的账本**|接入 DeepSeek，直接问「这个月最大的支出是什么」，回答基于真实账本数据|

## 星数曲线

```mermaid
xychart-beta
    title "jeanzxiang-xjz/my-cfo-agent 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-20", "2026-12-23", "2027-01-01"]
    y-axis "stars" 108 --> 120
    line [119, 111, 109, 110, 110]
```

2026-12-02 119 → 2027-01-01 110（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a18f3a22e321` · [字段定义](../../DATASET.md)*
