# aoci-spec/aoci-code

⭐ 3,335 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码代理提供 Git 版本化的代码库与数据库索引，作为长期上下文**

本地运行的 MCP 服务器加 CLI（Go 实现），让编码代理为代码库建立持久索引：模型为每个文件写一行 FRAS 条目（职责、关联、契约、约束），存于仓库内由 Git 版本化。MCP 服务器检测代码变更并发布需更新的条目，代理在完成任务后增量维护。支持 MySQL、PostgreSQL、openGauss 6.0.5 与 SQLite 的表级数据库索引。仅本地读写、不联网、不存储凭据。安装方式为下载 release 二进制包，源码构建需 Go 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每文件一行的 FRAS 索引，代理一次读取即可了解整个系统
- 索引随 Git 版本化，跨人员、跨代理、跨会话延续理解
- MCP 服务器检测变更并发布待更新条目，维护自动化
- 支持 MySQL/PostgreSQL/openGauss/SQLite 表级数据库索引

## 适用场景

- 让代理在大型代码库中免去每次任务重复检索与重读
- 接手既有系统时代理先读索引快速建立整体认知
- 团队或代理更换后延续项目上下文而无需重建

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1985 --> 3457
    line [2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335]
```

2026-11-19 2,107 → 2026-12-18 3,335（+1,228）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f256bd9296a2` · [字段定义](../../DATASET.md)*
