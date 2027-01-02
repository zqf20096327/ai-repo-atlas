# ethanplusai/sellbird

⭐ 13,368 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ethanplusai/sellbird) · [官网](https://sellbird.ai) · 个人维护

**跑在 Claude/ChatGPT 订阅上的开源冷邮件外联平台**

在本地运行的潜客开发与冷邮件外联流水线：按客户画像查找公司（默认 OpenStreetMap 数据源）、读取公司官网提取购买信号、定位决策人并验证邮箱、撰写个性化邮件序列、经用户批准后从 Gmail/Microsoft 365/SMTP 发送并处理回复。推理通过用户已有的 Claude Code CLI（Claude Pro/Max 订阅）或 Codex CLI（ChatGPT 订阅）完成，无模型 API 计费；默认所有外发需在 Outbox 中人工批准，提供仪表盘、`sellbird connect` 代理集成与导出 CSV 功能，许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 查找公司→读信号→找决策人→验证邮箱→写信发送→处理回复的完整流水线
- 通过 Claude Code CLI 或 Codex CLI 调用用户已有订阅，无 API key 与按 token 计费
- 默认外发需人工批准，含无模型参与的发送前检查与一键暂停
- sellbird connect 将卡片与侧边栏仪表盘接入 Claude Code、Claude desktop 与 Codex

## 适用场景

- 为我的产品自动寻找匹配的目标公司与决策人并发冷邮件
- 在 Claude Code 里直接问外联进展并批准待发邮件
- 验证后导出 CSV 给其他邮件序列工具使用

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The open-source outreach platform that lives inside your agent, on your Claude or ChatGPT plan.
> L9: Sellbird finds companies that need what you sell, finds the person who decides, checks their email address, writes e
> L71: Sellbird thinks through the Claude Code CLI on your Claude Pro or Max plan, or through Codex on a ChatGPT plan. The

## 星数曲线

```mermaid
xychart-beta
    title "ethanplusai/sellbird 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7269 --> 13922
    line [7823, 8024, 8352, 8516, 8752, 8988, 9942, 10414, 10673, 10840, 11026, 11419, 11550, 11707, 11799, 11899, 12003, 12095, 12199, 12403, 12577, 12689, 12802, 12923, 13257, 13368, 13368]
```

2026-12-03 7,823 → 2027-01-02 13,368（+5,545）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1eb5cff34eed` · [字段定义](../../DATASET.md)*
