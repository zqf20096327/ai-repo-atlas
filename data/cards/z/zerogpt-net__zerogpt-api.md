# zerogpt-net/zerogpt-api

⭐ 15 · PHP · 推送 2026-12-07 · [GitHub](https://github.com/zerogpt-net/zerogpt-api) · [官网](https://zerogpt.net) · 组织维护

**开发者：调用 REST 端点检测文本是 AI 生成还是人工撰写**

ZeroGPT AI 文本检测 API 的使用文档与示例代码仓库：发送文本到一个 POST 端点，返回 AI/Human 判定、强度分数（0-1）、判定等级与语言。提供 Node.js/Python/PHP 示例脚本，含认证、错误码、速率限制（每 key 每分钟 300 次）、幂等重试键等说明。API 为付费服务，需订阅套餐（月 $9.89 起，每月 1 万至 30 万次请求）并创建 API key；无免费使用。分数明确声明非概率，超长文本可能仅部分分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 POST 端点返回 AI/Human 判定、分数与五级证据强度
- 支持 100,000 字符以内的文本，语言可自动检测
- 幂等键（Idempotency-Key）保证重试不重复扣费
- 提供 Node.js/Python/PHP 三种示例脚本

## 适用场景

- 在我的应用里加入 AI 生成文本检测
- 批量审查提交内容是否由 GPT 类模型生成
- 检测结果需附带分数与证据等级做参考判断

## 场景标签

 · 领域:AI 内容检测/文本分析

## 证据(README 行号)

> L5:  Add AI-generated text detection to your application with one simple REST endpoint.
> L24: |🧠 **Clear verdict**|`AI` or `Human`, with a strength score and tier.|
> L303: No. The API needs a paid plan, starting with API Pro at $9.89 per month.

## 星数曲线

```mermaid
xychart-beta
    title "zerogpt-net/zerogpt-api 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-09 15 → 2026-12-12 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7beb2c4d4831` · [字段定义](../../DATASET.md)*
