# jeanzxiang-xjz/my-cfo-agent

⭐ 109 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jeanzxiang-xjz/my-cfo-agent) · [官网](https://www.jeanzcfo.cn/) · 个人维护 · 中文 README

**自托管私人财务 Agent：截图自动入账并对话分析现金流**

自托管、多用户的个人消费记账与分析系统：iPhone 快捷指令把支付账单截图 HTTPS 直传服务端，经本地 OCR（默认 RapidOCR，CPU 离线）与规则解析写入每人独立的 SQLite 账本，配 React 财务大脑 Web UI 展示周期统计、场景权重、现金流趋势与预算进度；对话分析接入 DeepSeek，仅注入裁剪过的账本上下文。适合想自动记账并用自然语言提问账本的个人用户。提供 Demo 模式零配置试玩，真实使用需 Python 3.10+、Node.js 与 DeepSeek API Key。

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

- 支付后快捷指令截图直传，OCR→规则解析→幂等入账全自动
- 本地 RapidOCR CPU 推理，免费离线，macOS Vision 与阿里云 OCR 可切换
- 每人独立 SQLite 账本物理隔离，截图与 OCR 全文证据可回溯
- 对话仅注入裁剪上下文并要求不编造账本外的交易

## 适用场景

- 支付后点一下快捷指令，自动记账不用手动维护
- 直接问账本这个月最大支出、外卖频率有没有变多
- 在自己服务器上多用户部署，家人各自独立账本
- 设日/周/月预算并追踪现金流趋势

## 场景标签

`OCR` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **支付后点一下，账单自动变成能分析、能追问的个人现金流系统。**
> L10: iPhone 快捷指令把账单截图直传服务端 → OCR 与规则解析 → 每人一个 SQLite 账本 → Web 财务大脑 + LLM 对话。
> L53: |💬|**可对话的账本**|接入 DeepSeek，直接问「这个月最大的支出是什么」，回答基于真实账本数据|

## 星数曲线

```mermaid
xychart-beta
    title "jeanzxiang-xjz/my-cfo-agent 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 108 --> 120
    line [119, 111, 109, 109]
```

2026-11-23 119 → 2026-12-22 109（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2b5628f82a48` · [字段定义](../../DATASET.md)*
