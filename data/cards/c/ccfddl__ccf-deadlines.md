# ccfddl/ccf-deadlines

⭐ 9,693 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ccfddl/ccf-deadlines) · [官网](https://ccfddl.com) · 组织维护 · 中文 README

**帮助科研人员追踪 CCF 及全球会议截稿日期**

以 YAML 文件维护的会议截稿日期数据仓库，覆盖 CCF/CORE/THCPL 等分级，条目包含摘要/投稿/rebuttal/录用通知等时间节点、时区与会议地点，支持 UTC-12~UTC+12、AoE 与太平洋时间。提供网页主站、表格版门户、微信小程序，以及 Python CLI、Raycast、Chrome 扩展、TUI、iCal 订阅、macOS 菜单栏等多种扩展形式；另提供只读 MCP 服务器供 AI 客户端检索会议、查询截稿与历史录用率，社区通过 PR 补充或更新会议条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 数据驱动的会议截止日期库，含 CCF/CORE/THCPL 三套分级
- 只读 MCP 服务器：会议检索、截稿/开放日期、历史录用率、时区转换
- 网页、微信小程序、CLI、iCal 订阅、Chrome 扩展等多种访问方式
- 社区通过 fork+PR 维护会议条目，含字段规范与默认时间约定

## 适用场景

- 查询某领域 CCF 会议今年的投稿截止日期
- 通过 iCal/菜单栏订阅跟踪多个会议截稿倒计时
- 在 AI 客户端中通过 MCP 检索会议信息与历史录用率
- 向数据集提交新会议或更新截稿信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: > Helping researchers track worldwide conference ddls through (agentic) collaboration.
> L33: CCFDDL provides a read-only Model Context Protocol (MCP) server for AI clients to search conferences, check publish
> L145: |`AI`|Artificial Intelligence|

## 星数曲线

```mermaid
xychart-beta
    title "ccfddl/ccf-deadlines 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9583 --> 9703
    line [9593, 9603, 9607, 9612, 9614, 9616, 9619, 9627, 9632, 9636, 9638, 9643, 9644, 9651, 9656, 9660, 9661, 9660, 9665, 9669, 9671, 9673, 9677, 9686, 9693]
```

2026-12-02 9,593 → 2026-12-31 9,693（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0cc602bb0fd0` · [字段定义](../../DATASET.md)*
