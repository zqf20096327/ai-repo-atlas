# RA-CONSULTING/Aureon-OS

⭐ 40 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/RA-CONSULTING/Aureon-OS) · [官网](https://aureonzorzatechnologies.pl) · 组织维护

**面向交易研究与可控自治任务的 AI 操作层系统**

由 R&A Consulting（Aureon Zorza Technologies）发布的 Python 3.11+ 项目，定位为证据密集型工作的 AI 操作层，包含自治 operator、交易研究、行星/HNC 研究与编码组件。README 明确当前发布边界与 go-live 均为 HOLD：守护式 smoke 关闭实盘交易与外部 LLM，exchange key 未设置则不产生真实订单；公开 MCP 仅开放只读的阶段 1-2，阶段 3-4（矿工、交易）保持关闭，并提供 require-pin 提交校验机制。提供 install.sh/install.cmd 安装脚本与离线 pytest 路径，附操作手册文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 守护式 smoke（--smoke）以离线适配器运行，强制关闭实盘交易与外部模型 HTTP
- 公开 MCP 服务器分 4 阶段开放，当前仅只读阶段 1-2 开放
- require-pin 机制校验源码与固定 commit（bb04503）的一致性
- 提供确定性的 HNC/Auris/QGITA 认知报告端点（evaluate_brain）

## 适用场景

- 在不连接交易所与外部 LLM 的前提下本地运行守护式验证栈
- 以只读模式获取行情数据与认知评估报告
- 按文档流程评估该项目当前可运行的边界状态

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **The operating system for evidence-heavy, high-control work: a grounded AI operating layer.**
> L41: The smoke sets `AUREON_AUTONOMY_MODE=guarded`, `AUREON_LIVE_TRADING=0`, `AUREON_DISABLE_REAL_ORDERS=1`, `AUREON_DIS
> L71: - **Public MCP stages 3 and 4.** `OPEN_PLAN_THROUGH` is 2. Stages 1 and 2 are the open read-only surface. Miner is 

## 星数曲线

```mermaid
xychart-beta
    title "RA-CONSULTING/Aureon-OS 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-12"]
    y-axis "stars" 35 --> 41
    line [36, 37, 38, 39, 40, 40]
```

2026-11-13 36 → 2026-12-12 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `1dc6ce358244` · [字段定义](../../DATASET.md)*
