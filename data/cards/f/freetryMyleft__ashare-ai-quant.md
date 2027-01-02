# freetryMyleft/ashare-ai-quant

⭐ 6 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/freetryMyleft/ashare-ai-quant) · [官网](https://freetrymyleft.github.io/ashare-ai-quant/) · 个人维护 · 中文 README

**给 A 股个人投资者的本地量化看盘与复盘工作台**

以 Python + 预编译前端构成的单机看盘/复盘系统：集成 Kronos K 线模型做个股与指数预演，输出防守位/止损位/操作建议；配合 TradingView Lightweight Charts K 线、Qlib 因子、HRP 配权、QuantStats 绩效与 DuckDB/SQLite 本地数仓。模拟仓含 T+1、佣金、涨跌停规则与定时任务。可选组件（torch/Kronos、duckdb、skfolio、本地 LLM）缺失时自动回退；不连真实券商账户，数据留本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kronos K 线模型隔离推理，覆盖个股、6 大指数、持仓批量预演
- 悬浮窗 AI 统计与识图助手，含 4 个只读工具与截图粘贴识别
- HRP 层次风险平价配权，skfolio 缺失时回退纯 NumPy
- DuckDB 本地数仓只读 SQL 查询，未装回退 SQLite WAL

## 适用场景

- 本地化看盘复盘，持仓数据不上传云端
- 对个股和指数做 K 线模型预演并参考防守/止损位
- 模拟仓演练交易规则并输出绩效报告
- 开发时用 Vite + TypeScript 扩展前端面板

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **A 股 AI 量化看盘与复盘台 · 本地优先 · 零重型依赖 · 集成清华 Kronos K 线大模型**
> L30: - **清华 Kronos K 线大模型全站融入**：隔离 `uv` 虚拟环境 + 子进程推理，Apple Silicon MPS 下单股/6 大指数仅需 1.6~4.7 秒，优先读取本地权重并给出 **防守位 / 止损位 / 止
> L48: |**Kronos K 线大模型全站预演**|覆盖 **个股 K 线**（叠加未来 5/10 日区间与止盈/防守/止损三线）、**6 大指数大盘预演**（上证/深证/创业板/沪深300/科创50/中证1000 + 总仓位建议）、*

## 星数曲线

```mermaid
xychart-beta
    title "freetryMyleft/ashare-ai-quant 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-26 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d92f7be68bd` · [字段定义](../../DATASET.md)*
