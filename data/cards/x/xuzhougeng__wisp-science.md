# xuzhougeng/wisp-science

⭐ 1,102 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/xuzhougeng/wisp-science) · [官网](http://wispscience.com/) · 个人维护 · 中文 README

**科研人员的本地优先桌面 AI 研究工作台**

面向科研工作流的桌面应用：内置 Agent 可读写项目文件、运行 shell、执行 Python/R 内核，通过 MCP 服务器查询 PubMed、GEO 等约 80 个科学数据库；支持注册本地、WSL 与 SSH 主机并提交长时任务，数据与凭证保留在本地（密钥存于系统 keyring）。计算结果、图表与决策记录保留在同一项目中，出版工作区可导出图表及对应代码为可验证的 Evidence Capsule。三平台提供签名安装包，另附 RNA-seq 无需 API key 的演示项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Agent 读写项目文件、运行 shell 并加载 SKILL.md 技能，默认启用审批门控
- 持久化 Python/R 内核，每会话独立隔离，可注册本地/WSL/SSH 主机提交长时任务
- 通过捆绑 MCP 服务器查询 PubMed、GEO 等约 80 个科学数据库
- 出版工作区收集图表及代码，冻结为可验证 Evidence Capsule

## 适用场景

- 用自然语言驱动 Agent 完成 RNA-seq 等生信分析流程
- 在本地管理文献检索、代码运行与论文图表的全过程记录
- 通过 SSH 将长时分析任务提交到远程服务器并查看实时日志
- 整理可复现的投稿材料，将图表与代码一起导出

## 场景标签

`科研工具` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Search the literature, run Python and R, query ~80 scientific databases, and
> L31: **An agent that does the work**
> L64: 2. Open a bundled demo — no API key needed — to see a full RNA-seq trajectory.

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/wisp-science 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1074 --> 1105
    line [1076, 1077, 1078, 1079, 1080, 1081, 1083, 1085, 1086, 1087, 1088, 1089, 1091, 1092, 1095, 1099, 1100, 1101, 1100, 1103, 1102, 1102]
```

2026-11-18 1,076 → 2026-12-17 1,102（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e5834cb2ef1` · [字段定义](../../DATASET.md)*
