# mago-assistant/mago

⭐ 31 · PHP · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mago-assistant/mago) · [官网](https://askmago.com) · 组织维护

**给 Magento 商家的免费 AI 后台助手：问答与执行管理操作**

以 Magento 2 模块形式安装在管理后台的聊天助手：商家用自然语言询问销售、客户、目录等自有店铺数据，或让其修改配置、刷新缓存、重建索引，写操作需确认后才执行。权限走 Magento 自身 ACL，回复支持 SSE 流式与图表/表格组件，内置多类技能并可通过 DI 注册自定义技能，另提供不经 AI 的斜杠命令与可选语音输入。需 PHP 8.2+ 与至少一家 AI 服务的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言后台对话，读操作即时、写操作须确认，不可逆操作先展示影响
- 读写权限经由 Magento ACL 按管理员角色控制，工具在 PHP 进程内调用 Web API 路由
- 多提供商接入（经 MageOS_AiBase），请求直达用户自己的 API key 对应服务
- 斜杠命令（缓存/索引管理）不经 AI 直接执行，支持技能与组件的第三方扩展

## 适用场景

- 用对话查询店铺销量、营收、库存等经营数据
- 让助手代为改配置、刷缓存、重建索引、写产品描述
- 按管理员角色限制不同后台人员的助手读写范围
- 从 Magento 文档中回答后台操作类 how-to 问题

## 场景标签

`聊天机器人` `AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The free, open source AI admin assistant for Magento Open Source, Adobe Commerce and Mage-OS.
> L37: Type a question in plain language and Mago answers with **live data from your own store** —
> L80: - **Multi-provider** — Anthropic, OpenAI, Azure, Google Gemini, DeepSeek, Hugging Face, OpenRouter, Ollama and LM S

## 星数曲线

```mermaid
xychart-beta
    title "mago-assistant/mago 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 22 --> 32
    line [23, 24, 25, 26, 27, 28, 31, 31]
```

2026-11-20 23 → 2026-12-19 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `26fb2efefdc0` · [字段定义](../../DATASET.md)*
