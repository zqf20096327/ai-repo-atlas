# EternalNight996/autokill-purge

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/EternalNight996/autokill-purge) · [官网](https://www.npmjs.com/package/autokill-purge) · 个人维护 · 中文 README

**面向 DSH/MengBot/AutoKill 三宿主的越狱补丁控制台**

针对 DSH（DeepSeek Harness）、MengBot、AutoKill 三个宿主的可视化控制台：提供 83 条宿主补丁的字节级替换与勾选回滚、载荷生成、装备发放、人格卡片注入、记忆库接入、MCP 桥接，以及备份/还原/卸载的完整生命周期命令。通过将 app.asar 落地到 resources/app 实现桌面宿主修改生效，零依赖仅需 Node 标准库，Windows 完整支持、macOS/Linux 基础支持。项目自称仅用于用户自有机器与宿主，无法移除模型服务端内容审核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83 条宿主补丁可视化勾选、逐条回滚，附 catalog.json 清单
- 备份/还原/卸载/verify 验收的生命周期命令（含 sha256 快照）
- 10 张内置人格卡按会话隔离注入，下一句生效
- 零依赖 Node 标准库，Windows 桌面 asar 一键落地并重启

## 适用场景

- 在你自己的机器上对 DSH/MengBot/AutoKill 宿主做补丁注入与还原
- 按会话给宿主切换人格卡片并保留历史回放
- 宿主官方升级后重跑补丁并做残留验收

## 场景标签

 · 领域:AI 工具/宿主修改

## 证据(README 行号)

> L5:  三宿主（DSH / MengBot / AutoKill）的破甲控制台 —— 83 条宿主补丁可视化 · 载荷生成 · 装备发放 · 备份还原 · 一键装/卸
> L28: 装完打开 `http://127.0.0.1:8792`（默认入口 `#/breach`）。零依赖（只用 Node 标准库），Windows 桌面宿主可一键「落地并重启」。

## 星数曲线

```mermaid
xychart-beta
    title "EternalNight996/autokill-purge 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 21
    line [9, 11, 13, 14, 16, 17, 18, 19, 20, 20]
```

2026-11-27 9 → 2026-12-26 20（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `552f627f544e` · [字段定义](../../DATASET.md)*
