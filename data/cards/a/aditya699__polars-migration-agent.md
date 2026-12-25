# aditya699/polars-migration-agent

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aditya699/polars-migration-agent) · 个人维护

**将 pandas 报表迁移到 Polars 并用影子测试逐行验证的 agent**

面向数据团队的代码迁移 agent：用 Claude 逐函数翻译 pandas 报表为 Polars，经安全审查（限制导入、禁文件/网络访问与 eval）后，pandas 与 Polars 两版本在同数据上影子运行，外连接逐行比较并带提示回传差异，循环修复直至输出一致，再在 500 万行全量数据上复核并计时。含数据生成器、FastAPI 后端与 React 仪表盘；无 API key 时可用 LLM_PROVIDER=fake 回放录制翻译运行完整流程，仅支持示例报表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- translate→safety review→shadow run→compare→fix→verify 的闭环迁移流水线
- 影子测试逐行比较，float 容差与 500 万行指纹模式
- 生成代码安全审查：仅允许 Polars 导入、禁 eval 与文件/网络访问
- LLM_PROVIDER=fake 离线回放录制翻译，无需 API key 即可跑完整循环

## 适用场景

- 把现有 pandas 报表脚本迁移到 Polars 并验证数值完全一致
- 对比 pandas 与 Polars 在自己数据上的耗时与峰值内存
- 离线演示/评估 LLM 代码迁移修复循环的收敛能力

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: This project is an agent that migrates a pandas report to Polars and proves it with
> L55: - **Migration agent.** Claude translates one function at a time with structured outputs, then
> L70: - **Offline demo and evaluation.** `LLM_PROVIDER=fake` replays recorded translations, so the

## 星数曲线

```mermaid
xychart-beta
    title "aditya699/polars-migration-agent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `967dc3a21c87` · [字段定义](../../DATASET.md)*
