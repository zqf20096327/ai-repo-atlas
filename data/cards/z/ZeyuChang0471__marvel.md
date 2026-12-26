# ZeyuChang0471/marvel

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/ZeyuChang0471/marvel) · 个人维护 · 中文 README

**A股多Agent投研分析系统：9位AI分析师到最终决策**

基于 TauricResearch/TradingAgents 的 A 股特化 fork，以 14 阶段流水线组织分析：9 个分析师（市场/舆情/新闻/基本面 + 政策/游资/解禁/量价/宏观）生成研报，经质量门控、多空辩论、交易、风控后输出五档信号决策报告。数据源为 mootdx/东财/新浪/同花顺等免费接口，无需 API Key；LLM 须用 API Key 模式（每次分析 30-50 次调用），支持双 LLM 配置（quick/deep think）。提供 CLI 与 Streamlit Web UI，支持 Docker、SQLite 断点续跑、Markdown/PDF 报告导出。整体按非商业许可分发，声明仅供学习研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个分析师角色，含政策/游资/解禁等 A 股特化角色
- 14 阶段流水线：质量门控→多空辩论→风控→最终决策
- 免费 A 股数据源直连（mootdx/东财/新浪/同花顺），东财请求内置限流防封
- CLI 与 Streamlit Web UI 双入口，Docker 支持，SQLite 断点续跑

## 适用场景

- 输入 6 位 A 股代码生成一份多 Agent 投研分析报告
- 学习多 Agent 辩论架构在 A 股场景的工程落地
- 本地部署 Web UI 批量跑个股分析并导出 Markdown/PDF 报告

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L4:  基于 TauricResearch/TradingAgents 的 A 股深度特化 fork
> L59: 进度条共 **14 个阶段**：9 个分析师 → 质量门控 → 投研辩论 → 交易 → 风控 → 最终决策
> L282: - **模型自选**：侧边栏支持 9 个 LLM 供应商切换（MiniMax/DeepSeek/Qwen/GLM/OpenAI/Anthropic/Google/xAI/Ollama）

## 星数曲线

```mermaid
xychart-beta
    title "ZeyuChang0471/marvel 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-26"]
    y-axis "stars" 28 --> 33
    line [32, 29, 29]
```

2026-11-27 32 → 2026-12-26 29（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2b17a012abd` · [字段定义](../../DATASET.md)*
