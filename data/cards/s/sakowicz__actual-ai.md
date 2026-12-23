# sakowicz/actual-ai

⭐ 561 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/sakowicz/actual-ai) · 个人维护

**为 Actual Budget 用 LLM 自动分类未归类交易的工具**

以 Docker 容器运行的辅助应用：读取 Actual Budget 中的未分类交易，将描述、金额、备注等字段填入可自定义的 Handlebars 提示模板发给 LLM，回写分类结果，并在备注中标记 guessed/not-guessed 以便复查。支持按 cron 定时运行、同步账户、为新交易建议并自动创建新类别、通过 ValueSerp 网络搜索补充陌生商户信息、dry run 预演模式与每分钟请求/token 限流覆盖。依赖 Actual 服务器实例；OpenID 登录需改用会话令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Google Generative AI、Ollama 及兼容 API（OpenRouter/Requesty/UberLLM）作为后端
- PROMPT_TEMPLATE 环境变量配合 Handlebars 变量自定义分类提示词
- 可建议并自动创建新类别，未命中交易标记 #actual-ai-miss 并支持重跑
- cron 定时任务、dry run 模式与按部署覆盖的请求/token 限流

## 适用场景

- 自动归类 Actual Budget 里长期未处理的交易
- 让 LLM 为不符合现有类别的交易扩充预算类别
- 陌生商户较多时借助网络搜索辅助分类
- 先用 dry run 预览再实际写入分类结果

## 场景标签

 · 领域:个人财务/记账工具

## 证据(README 行号)

> L13: This is a project that allows you to categorize uncategorized transactions
> L15: using OpenAI, Anthropic, Google Generative AI, Ollama
> L22: The app sends requests to the LLM to classify transactions based on their description, amount, and notes.

## 星数曲线

```mermaid
xychart-beta
    title "sakowicz/actual-ai 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 543 --> 562
    line [544, 546, 548, 550, 551, 552, 553, 554, 556, 557, 558, 560, 561, 560, 561, 561]
```

2026-11-24 544 → 2026-12-23 561（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-25 · 置信度 high · 依据 README sha `eed058c32bec` · [字段定义](../../DATASET.md)*
