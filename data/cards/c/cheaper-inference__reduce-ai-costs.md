# cheaper-inference/reduce-ai-costs

⭐ 102 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cheaper-inference/reduce-ai-costs) · [官网](https://www.cheaperinference.com) · 组织维护

**扫描代码中 OpenAI/Anthropic 调用并估算切换推理商后的省钱幅度**

本地运行的审计 CLI 与 agent 技能：读取源码识别模型调用、读取账单导出（CSV/JSON/JSONL）、对照公开价格表生成逐文件的成本对比报告，并可通过 diff 预览将 SDK 客户端切换到 Cheaper Inference；支持用量记录库、试点前后验证（成本/失败率/延迟）与 GitHub Action 成本检查。代码与用量数据留在本地，审计不发送推理请求；试点需单独 API key，定价对比无法保证模型在生产环境可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地扫描 JS/TS/Python SDK 调用并按文件给出切换/保留建议
- 支持读取 OpenAI、Anthropic、OpenRouter、Langfuse、OmniRoute 格式的用量导出
- 提供 Node.js 与 Python 用量记录库（track_usage/trackUsage）
- 提供 GitHub Action 在 PR 中标记成本上升

## 适用场景

- 按月账单评估哪些文件切换推理商可省钱
- 在代码库中记录 token 用量并生成成本报告
- 在 PR 中拦截成本上升的改动

## 场景标签

 · 领域:LLM 基础设施/推理成本管理

## 证据(README 行号)

> L3: Find which OpenAI and Anthropic calls would cost less on Cheaper Inference while keeping the same models. Compare yo
> L36: |Just the code|`reduce-ai-costs` finds model calls and shows unit prices.|
> L52: The report shows how much known spend it could compare and which requests it excluded. The scanner recognizes commo

## 星数曲线

```mermaid
xychart-beta
    title "cheaper-inference/reduce-ai-costs 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 111
    line [12, 23, 48, 63, 102, 102]
```

2026-12-27 12 → 2027-01-02 102（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a7c96246007d` · [字段定义](../../DATASET.md)*
