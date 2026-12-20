# chaehyun2/claudetuner

⭐ 35 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/chaehyun2/claudetuner) · [官网](https://claudetuner.com) · 个人维护 · 中文 README

**监控 Claude/ChatGPT/Gemini 用量上限与重置预测的浏览器扩展**

Chrome 扩展加网页仪表盘：读取用户已登录的 Claude、ChatGPT（Codex）、Gemini 账户用量端点，展示实时 5 小时/7 天用量仪表、重置倒计时与消耗率预测，并支持订阅计划（Pro/Max 5x/Max 20x）的 what-if 模拟与适配度评分；团队仪表盘提供逐成员分析、越限追踪与访问控制。快照发送至其 API 服务器存储与计算，服务器可自托管；仓库不含私有 vendor-ai 模块，裸克隆无法作为未打包扩展直接加载，需使用商店构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 5h/7d 用量仪表与重置预测，含 Claude Code 共享池用量
- Pro/Max/Max 20x 计划 what-if 模拟与升级建议
- 免费团队仪表盘：逐成员分析、越限追踪、访问控制
- AI Cross-Check：三模型并排回答，无需 API key

## 适用场景

- 重订阅前查看用量何时触顶与何时重置
- 团队管理员监控各成员 AI 用量与越限情况
- 比较不同订阅计划是否适合自己的用量

## 场景标签

 · 领域:LLM 生态/监控工具

## 证据(README 行号)

> L19: AI rate limits are opaque — you don't know how much you've used, when it resets, or whether your plan is right for 
> L136: You ──→ Claude.ai / ChatGPT / Gemini ──→ Claude Tuner extension ──→ Claude Tuner API server
> L144: 1. **Collect** — The extension reads the same account usage endpoint claude.ai itself uses, plus ChatGPT and Gemin

## 星数曲线

```mermaid
xychart-beta
    title "chaehyun2/claudetuner 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-21 35 → 2026-12-20 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cffb9b279ea2` · [字段定义](../../DATASET.md)*
