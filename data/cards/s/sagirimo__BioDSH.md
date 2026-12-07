# sagirimo/BioDSH

⭐ 69 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/sagirimo/BioDSH) · 个人维护 · 中文 README

**给临床医生和湿实验科研人员的自然语言生信分析桌面 Agent**

基于 DeepSeek Harness 的生信 Agent，提供一键安装桌面应用与 dsh 插件两种形态。用户导入单细胞 h5ad、计数矩阵、临床表格等数据后用自然语言提问，Agent 自动加载技能、编写并运行代码、输出结论与图表。内置 17 个官方分析技能（单细胞 QC/聚类/注释、limma-voom、生存分析等），统计技能与 R 在数万例上核对；支持技能库自动选择、收敛守卫、离线模式与会话日志审计。桌面应用基于 Tauri 构建，源码 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个官方分析技能与 2000+ 社区技能的自动选择加载
- 离线模式下仅连接本机或内网模型，原始文件不改动、每次分析写入新目录
- append-only 会话日志支持审查、导出
- 完成的可分析可保存为工作流复用，或从脚本/笔记本生成

## 适用场景

- 用自然语言比较响应组与非响应组的基因表达差异
- 无编程环境下做单细胞 QC、聚类与注释
- 医院/实验室内网离线环境中运行生信分析
- 将既有 R/Python 分析脚本转换为可复用工作流

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A bioinformatics agent for clinicians and wet-lab scientists. Describe the analysis in plain language and get the 
> L11: You add your data (single-cell `h5ad`, count matrices, clinical tables, gene lists…) and ask a question such as *"D
> L13: BioDSH runs on your own computer and is built on DeepSeek Harness (dsh). It comes in two forms: a one-click **deskt

## 星数曲线

```mermaid
xychart-beta
    title "sagirimo/BioDSH 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 64 --> 71
    line [65, 66, 68, 69, 70, 69, 69]
```

2026-11-07 65 → 2026-12-07 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ad44892e5d78` · [字段定义](../../DATASET.md)*
