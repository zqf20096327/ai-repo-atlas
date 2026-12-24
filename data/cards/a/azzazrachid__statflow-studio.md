# azzazrachid/statflow-studio

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/azzazrachid/statflow-studio) · [官网](https://azzazrachid.github.io/statflow-studio/) · 个人维护

**给非技术用户的 AI 引导式可视化统计分析桌面应用**

基于 Tauri 的桌面统计分析应用：拖拽节点组成可视化工作流，读取 CSV/Excel/SPSS/Stata/Parquet/SQLite，执行描述统计、t 检验、ANOVA、回归、信度与因子分析等，统计代码对照 R 参考结果验证，结果按内容哈希缓存保证可复现，并可导出 Word/PDF/HTML 报告与 Python/R/Quarto 代码。Flow Guide 支持自然语言提问生成分析计划，AI 默认关闭、可选用 Ollama 或 Claude key；界面提供英/法/阿拉伯语（RTL）。目前为 v0.4 预览版，仅提供 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可视化工作流画布，14 个数据准备节点与经典统计检验（对照 R 验证）
- Flow Guide 自然语言生成分析计划，AI 可离线（Ollama）或 Claude key，默认关闭
- Word/PDF/HTML 报告与 Python/R/Quarto 代码导出，阿拉伯语 RTL 支持
- 完全离线可用，无账号无遥测，无需管理员权限安装

## 适用场景

- 不写代码完成从原始数据到统计报告的分析
- 教学场景中引导学生按步骤学习统计分析（Academy 20 个任务）
- 阿拉伯语环境下做 RTL 语言的问卷数据分析与报告
- 无网络或需要数据隐私的本地统计分析

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: - **Trustworthy** — every number comes from tested statistical code, validated against reference results; the AI ne
> L26: - **Private** — works fully offline; no account, no telemetry. AI is optional and off by default (local model or yo
> L51: |Flow Guide — ask in your own words → editable plan → approve → answer (AI off, Ollama or Claude key)|✅ v0.3 *(Prev

## 星数曲线

```mermaid
xychart-beta
    title "azzazrachid/statflow-studio 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-20 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `adeeec6a1a78` · [字段定义](../../DATASET.md)*
