# Hassaan146/ai-fashion-sales-assistant

⭐ 20 · JavaScript · 推送 2026-12-10 · [GitHub](https://github.com/Hassaan146/ai-fashion-sales-assistant) · [官网](https://ai-fashion-sales-assistant.vercel.app) · 组织维护

**服装品牌的多渠道 AI 销售客服：从问候到确认订单**

面向服装品牌的 AI 销售助理项目，统一代码库包含 React 前端、Express+MongoDB 后端与 Python AI 自动化引擎，处理 Instagram DM、WhatsApp 消息、商品推荐与订单管理。AI 引擎分两阶段：先抽取 11 类意图与实体（LLM 加规则快速路径），再走对话状态机输出文本、下一状态与订单草稿。规则快速路径可 100% 离线运行，多词自然语言句需配置 LLM API key。注意：Python 引擎尚未接入 Node 后端，后端目前使用自带的 OpenAI 轻量服务，接线为后续任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 类意图+实体抽取，规则快速路径可离线运行（164 个测试无需 API key）
- 单一集成接口 handle_message() 返回 text/next_state/order_draft
- 终端聊天入口 chat.py 提供离线与 LLM 两种模式
- 前端（React/Vite/Tailwind）、后端（Express+MongoDB+JWT）、Python 引擎统一分支管理

## 适用场景

- 代替人工处理 Instagram/WhatsApp 来的服装咨询
- 按颜色、尺码、价格条件向顾客推荐商品并生成订单
- 团队按 AI/后端/前端三个组并行开发销售自动化系统

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: |AI automation (Python)|Grok (LLaMA 3.3) via LangChain + rule-based fast path|
> L43: uv run pytest -q        # 164 tests — runs offline, no API key needed
> L74: > **Integration status:** the Node backend currently ships its own lightweight

## 星数曲线

```mermaid
xychart-beta
    title "Hassaan146/ai-fashion-sales-assistant 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-31 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8d934f49e2b7` · [字段定义](../../DATASET.md)*
