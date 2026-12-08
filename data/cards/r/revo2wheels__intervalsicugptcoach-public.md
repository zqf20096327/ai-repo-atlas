# revo2wheels/intervalsicugptcoach-public

⭐ 53 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/revo2wheels/intervalsicugptcoach-public) · [官网](https://www.montis.icu) · 个人维护

**基于 Intervals.icu 数据的确定性耐力训练教练引擎**

Montis.icu 围绕 Intervals.icu 运动员数据构建确定性耐力训练引擎：先校验数据证据、经分层流水线（数据获取、完整性审计、性能智能、纵向适应进展、自适应决策）生成受治理的训练状态与决策，再由下游语言模型将该语义结果转为对话。提供浏览器/PWA 应用、ChatGPT 插件（MCP）、Claude 等 MCP 客户端、REST API 与本地 CLI 等接入方式；本地 --direct 模式用用户自己的 Intervals.icu API key 在本机运行。托管服务的基础设施为私有，MIT 仓库仅含引擎与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tier-0 至语义输出的确定性审计流水线，含版本号（PI_v1.62、ESPE_v1.21、ADE_v2.21）
- 语言模型位于引擎下游，仅解释受治理结果，不独立生成训练决策
- 通过 Montis MCP 服务同时接入 ChatGPT 插件、Claude 及其他 MCP 客户端
- 本地 --direct 模式无需 Montis 服务器，读取用户自有 Intervals.icu 数据

## 适用场景

- 分析我在 Intervals.icu 上的训练负荷与能力变化
- 让 AI 客户端通过 MCP 查询我的受治理训练状态
- 在本机用自有 API key 跑完整的训练审计报告

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Montis.icu is a deterministic endurance coaching engine built around Intervals.icu data. It validates athlete eviden
> L13: Montis controls the coaching intelligence. AI explains and discusses the result — it does not independently invent 
> L15: The language model is downstream of the engine. It receives governed semantic output and turns that result into use

## 星数曲线

```mermaid
xychart-beta
    title "revo2wheels/intervalsicugptcoach-public 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-12-04", "2026-12-08"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-08 51 → 2026-12-08 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `605d144e5459` · [字段定义](../../DATASET.md)*
