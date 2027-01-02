# taxueseek/argo

⭐ 314 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/taxueseek/argo) · 组织维护 · 中文 README

**为 AI agent 提供跨 300+ 源的本地+网页搜索与证据核验**

面向 AI agent 的开源搜索与证据核验引擎，支持本地文件/代码检索（local-seek）与 18 种语言的网页搜索，通过域名与语言路由分发到学术、金融、代码、AI 搜索等来源；无 API key 时回退到免密引擎。输出紧凑的 --yaml/--agent 格式以减少 token，内置 --verify/--numverify 抓取全文做事实打分，附带零 LLM 评判的基准评估器。提供 MCP、CLI 与 Skill 三种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地检索 + 网页搜索双通道，18 种语言域名路由
- 免密引擎回退，可选 key（DeepSeek/Yuanbao/Tavily/Exa 等）
- 内置 argo-rank 排序库：RRF 融合、五维重排、数值核验
- fast/auto/deep/budget 四档预算模式

## 适用场景

- 给 Claude Code/Cursor 等 agent 接入统一搜索工具
- 为 agent 高频查询控制 API 成本
- 生成带来源与缺口分析的研究 dossier

## 场景标签

`语义搜索` `科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L33: **Argo** is an open-source **local + web search**, web-fetch, and evidence-verification engine **purpose-built for 
> L38: > - **Built for Agent Context**: Self-describing offline flags (`argo search --schema`), lossless compact `--yaml` 
> L158: |**Runtime Core**|CLI / pipeline / MCP|Python 3.9+ (`pyyaml`); `argo-rank` bundled (`ARGO_RANK_V2=1`); Node.js 18+

## 星数曲线

```mermaid
xychart-beta
    title "taxueseek/argo 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 289 --> 317
    line [291, 292, 293, 294, 293, 295, 294, 295, 296, 297, 298, 299, 309, 315, 314, 314]
```

2026-12-03 291 → 2027-01-02 314（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `52b0663ac740` · [字段定义](../../DATASET.md)*
