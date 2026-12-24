# martian-707/Wind-Tunnel-Time-Saving-LLM-707

⭐ 3 · JavaScript · 推送 2026-12-17 · [GitHub](https://github.com/martian-707/Wind-Tunnel-Time-Saving-LLM-707) · 个人维护

**风洞试验段筛选与排程优化工具，可接本地 LLM 辅助**

面向风洞试验工程师的全栈本地应用：按模型尺寸、迎风面积、天平分量等条件筛选设施试验段，比较两种运行顺序并记录假设，给出建模时间节省与成本估算。分析层为确定性资格检查、有界序列优化与显式时间成本计算，证据层用 BM25 关键词检索。LLM 辅助为可选项：通过本地 Ollama 生成带引用的草稿与抽取，模型不可用时回退到搜索/模式抽取。单用户仅回环访问，需 Node.js 24+，SQLite 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性试验段筛选与排程对比（示例 238→162 分钟）
- BM25 关键词检索，LLM 回答须返回支持段落与引用
- 可选本地 Ollama 结构化输出模型，无 API key
- 免安装 HTML 版与本地服务器版两种运行方式

## 适用场景

- 筛选哪些风洞试验段满足拟议试验活动的条件
- 比较不同运行顺序可节省的预订时间
- 整理设施来源记录并导出带出处的 HTML 报告

## 场景标签

 · 领域:航空航天/工程试验规划

## 证据(README 行号)

> L30: |Cited LLM drafts and LLM-assisted extraction|No|Optional Ollama|
> L43: The application uses a local Ollama chat endpoint. Choose an installed model that supports structured outputs. The 
> L81: - **Analysis** uses deterministic eligibility checks, bounded sequence optimisation and explicit time and cost calc

## 星数曲线

```mermaid
xychart-beta
    title "martian-707/Wind-Tunnel-Time-Saving-LLM-707 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f7a5ae36db2` · [字段定义](../../DATASET.md)*
