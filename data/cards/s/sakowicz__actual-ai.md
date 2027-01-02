# sakowicz/actual-ai

⭐ 560 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sakowicz/actual-ai) · 个人维护

**用 LLM 为 Actual Budget 自动分类未归类交易**

对接 Actual Budget 记账服务的辅助工具：读取未归类交易，将描述、金额、备注、收款人等字段送入 LLM 完成分类，并回写标注（已猜/not guessed 标记）。支持定时 cron 运行、分类前同步账户、为新交易建议并自动创建新分类、通过 ValueSerp 网络检索陌生商户信息辅助判断、跳过转账类交易、限速覆盖与 dry-run 预览模式。以 Docker 容器方式部署，通过环境变量配置功能开关与提示词模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用 LLM 按描述/金额/备注分类交易并回写标注
- 支持 OpenAI、Anthropic、Google、Ollama 及兼容 API（OpenRouter 等）
- 可建议并自动创建新分类，cron 定时或启动时运行
- 提供 dry-run 预览、转账跳过正则与限速配置

## 适用场景

- 自动给 Actual Budget 里堆积的未归类交易打分类
- 定时跑批处理新导入的银行账单交易
- 让 LLM 为不适配现有类目的交易扩展分类体系

## 场景标签

 · 领域:个人财务/记账工具

## 证据(README 行号)

> L13: This is a project that allows you to categorize uncategorized transactions
> L22: The app sends requests to the LLM to classify transactions based on their description, amount, and notes.

## 星数曲线

```mermaid
xychart-beta
    title "sakowicz/actual-ai 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2027-01-02"]
    y-axis "stars" 550 --> 562
    line [551, 552, 553, 554, 556, 557, 558, 560, 561, 560, 561, 560, 560]
```

2026-12-04 551 → 2027-01-02 560（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d11a7f1e21c1` · [字段定义](../../DATASET.md)*
