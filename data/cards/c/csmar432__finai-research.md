# csmar432/finai-research

⭐ 84 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/csmar432/finai-research) · [官网](https://csmar432.github.io/finai-research/) · 个人维护 · 中文 README

**经济金融实证研究的可核验 AI 工作流：从选题到可复现论文**

以 Python 包与 CLI（finai 命令）形式提供的实证研究工作流，覆盖选题澄清、文献检索、新颖性查重、因果识别（DID/IV/RDD/SDID/GMM 等 63 个方法模块）、数据获取、实证实验室、零漂移 LaTeX 成稿与红队审稿 8 个阶段。核心机制包括 `\empval{}` 数值账本绑定实证包、DOI 交叉核验审计、Fail-Closed 数据路由（禁止静默合成数据）、43 个 MCP 数据源分档接入，以及向 36 款 AI IDE/CLI Agent 一键写入配置与 18 个 Skills。README 要求 AI 生成结果须经研究者独立核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轨闭环：实证轨与写作轨经 empirical_package.json 契约与人工门控串联
- \empval{} 零漂移数值账本与 3 层反 DOI 劫持审计
- 6 类因果路由 + d-separation DAG，覆盖交错 DID、IV/2SLS、RDD、SDID 等
- 43 个 MCP 数据源按内存与权限分 4 档 Profile 接入

## 适用场景

- 按《经济研究》/AER 等期刊规范完成实证论文全流程
- 用本地面板数据跑因果识别与稳健性检验
- 为多款 AI IDE/CLI Agent 批量配置学术研究技能与 MCP 数据源
- 导出 AEA 复现包以支撑论文投稿复现要求

## 场景标签

`工作流自动化` `金融量化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5:  面向经济与金融实证研究的下一代可信 AI 研究操作系统
> L47: FinAI 将 **实证轨（Empirical Track）** 与 **写作轨（Writing Track）** 解耦，并通过 **结构化实证契约（`empirical_package.json`）与人工门控（HITL）** 串
> L64: > 完整 18 个跨平台同步技能还包括：`fin-full-pipeline`（全流程编排）、`fin-brief-generator`（研究简报生成）、`fin-arch-diagram`（学术机制图绘制）与 `fin-pape

## 星数曲线

```mermaid
xychart-beta
    title "csmar432/finai-research 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2027-01-02"]
    y-axis "stars" 80 --> 116
    line [112, 113, 88, 83, 84, 84]
```

2026-12-04 112 → 2027-01-02 84（-28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f9a637d3d161` · [字段定义](../../DATASET.md)*
