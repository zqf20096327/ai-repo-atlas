# Higangssh/homebutler

⭐ 444 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**给 homelab 用户的运维工具：报告服务器上值得注意的变化**

单二进制 Go 工具，为自托管服务器做变更检测与运维巡检：以快照对比生成报告，按 8 种变更类型（gone/new/replaced/image/state/port/disk/skipped）命名具体差异；附带 doctor 健康检查、崩溃日志观察、备份与恢复演练（启动归档容器验证可还原）、应用一键安装与可回退更新、端口清单与多服务器 SSH 管理。变更判定为书面规则而非模型；另提供 Web/TUI 面板、Telegram 通知与对话（可选接入模型），内置只读 MCP server 供 agent 查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 快照对比报告，8 种变更类型区分同名容器被替换等情形
- backup drill 将归档在独立容器中启动并要求健康检查通过
- 内置 MCP server，agent 以 JSON 获取报告、无需 shell
- 多服务器经 SSH 管理，目标机器无常驻 agent

## 适用场景

- 每天早晨自动收到服务器变更报告
- 验证备份归档是否真的能恢复
- 让 AI 助手以只读方式检查服务器状态
- 统一管理多台 homelab 服务器的巡检与备份

## 场景标签

 · 领域:服务器运维/自托管工具

## 证据(README 行号)

> L60: - **The judgement is a written rule, not a model.** What earns a line, and what is left out on purpose, is on one p
> L225: Send `/report` or `/doctor` to your own bot, or ask in plain words with a model you choose, a local one included. 
> L230: An agent gets the same report as a person, as typed JSON, and no shell. This config can only look:

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 399 --> 448
    line [403, 408, 409, 410, 412, 414, 415, 417, 418, 419, 423, 425, 426, 429, 430, 432, 434, 435, 436, 440, 444]
```

2026-11-26 403 → 2026-12-25 444（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `39f97e851005` · [字段定义](../../DATASET.md)*
