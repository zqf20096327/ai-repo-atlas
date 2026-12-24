# hpoenixf/fundlix

⭐ 58 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

自托管的财富管理与投资研究工作台，含 Agent/CLI、Data、Eval、Agent Engineering Suite 四个模块：提出研究问题、查看引用来源、从引用回到 PDF 原页并重新打开同一报告。执行路径为请求→权限与上下文→执行→原始证据→保存→重开/交付，支持定时研究与任务持久化，Worker 日志含 15 分钟去重。离线 demo 无需模型 key 或数据库；真实研究需配置自有模型与工具。明确不执行交易，可信插件在无沙箱下运行本地 JavaScript。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用可回溯至 PDF 原始页面并重开同一报告
- 离线 CLI demo 无需模型 key、数据库即可运行
- 模块化生态：Agent/CLI、Data、Eval、工程套件
- durable execution 与 Worker 日志去重（15 分钟）

## 适用场景

- 查证基金涨幅跑输基准的原因并核对引用来源
- 从财务文件生成可复算的图表报告
- 对已保存的回答做模型或人工复核评分
- 本地自托管管理个人投资研究资料

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **Fundlix is a self-hosted workspace for wealth management and investment research.** Follow a citation back to its 
> L19: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L28: Try the standalone CLI from an empty directory: `npm exec --yes --ignore-scripts --package=@fundlix/cli@latest -- f

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 53 --> 59
    line [54, 57, 58, 58]
```

2026-12-18 54 → 2026-12-24 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `deeefc0c8447` · [字段定义](../../DATASET.md)*
