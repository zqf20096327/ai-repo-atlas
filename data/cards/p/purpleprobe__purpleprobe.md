# purpleprobe/purpleprobe

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/purpleprobe/purpleprobe) · [官网](https://purplesecurity.org) · 组织维护

**给安全团队的开源 LLM 驱动自主渗透测试控制台**

基于 FastAPI + Angular 的多租户渗透测试平台：定义授权范围后启动任务，由 agent 循环执行侦察与 Web 检查，在一次性 Docker 沙箱容器中运行 nmap/sqlmap，记录发现、流量与资产；每条工具命令先经组织级拦截规则与人工审批（Go/No-Go）。按 org_id 隔离数据，LLM 密钥按组织加密存储。README 声明为 v0.1 早期阶段，自主 agent 循环目前为确定性启发式模拟而非完整 LLM 规划器，可申请贡献或合作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条工具命令经拦截规则与人工审批后才运行
- nmap/sqlmap 在网络隔离的一次性 Docker 沙箱中执行
- 多租户设计：按 org_id 隔离，角色分级 owner/admin/operator
- 支持 MCP、技能、工具目录与按组织配置 LLM 密钥

## 适用场景

- 对自己拥有书面授权的系统执行自主渗透测试
- 安全团队按组织管理测试范围、发现与审批队列
- 搭建带人工管控的 red team 操作台

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **An open-source, LLM-driven autonomous penetration-testing control room.**
> L32: An agent loop plans recon and web checks, runs real tools (nmap, sqlmap) inside throwaway sandbox
> L106: |Autonomous agent loop|**Simulated**: a deterministic heuristic (recon, then a web check), not yet a full LLM plan

## 星数曲线

```mermaid
xychart-beta
    title "purpleprobe/purpleprobe 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 15
    line [7, 8, 10, 11, 12, 13, 14, 14]
```

2026-12-21 7 → 2027-01-02 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `be91993d0109` · [字段定义](../../DATASET.md)*
