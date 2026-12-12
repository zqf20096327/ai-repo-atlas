# shayu1314/ARTEX

⭐ 5 · C · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/shayu1314/ARTEX) · 个人维护 · 中文 README

**LLM 多 Agent 驱动的自主渗透测试平台，供红队自动化执行**

Go 后端 + Next.js 前端的渗透测试系统：一键任务由 planner 拆解目标，六类专职 agent（信息收集/资产梳理/漏洞发现/漏洞利用/内网渗透/云安全）并行执行，围绕探索图与资产图双图架构记录推进链与资产覆盖。集成 nuclei 模板、nmap/fscan 等扫描与隧道工具，带命令拦截、LLM 兜底审批与人工确认等护栏。运行依赖 PostgreSQL，探索需配置 LLM API Key；支持 Docker、二进制与源码编译部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专职角色 agent：目标拆解→多 Agent 规划→并行执行→复盘
- 探索图 + 资产图双图架构，支持资产覆盖度矩阵与力导向可视化
- 命令拦截、LLM 兜底审批、人在环路确认与全程留痕回放
- 支持 ScopeSentry 资产同步、MITM 流量录制与漏洞实时推送

## 适用场景

- 红队按目标一键发起自动化渗透战役
- 对企业资产做测绘并跟踪已测/未测覆盖度
- 内网渗透中自动搭建隧道与横向移动
- 漏洞修复后发起 AI 复测并留存证据

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: AI 自主渗透测试系统（Go 后端 + Next.js 前端）
> L62: - 一键任务：目标拆解 → 多 Agent 规划 → 并行执行 → 复盘，全程自动化
> L328: ARTEX 是一套 **LLM 多 agent 驱动的自主渗透系统**：Go 单体后端（内嵌 Next.js 前端）+ PostgreSQL，agent 能力由 `norma` SDK 提供（`agentcore` / `too

## 星数曲线

```mermaid
xychart-beta
    title "shayu1314/ARTEX 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8f3ad5891fd3` · [字段定义](../../DATASET.md)*
