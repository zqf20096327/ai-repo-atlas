# milo-reno/ARTEX-Reno

⭐ 6 · Go · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/milo-reno/ARTEX-Reno) · 个人维护 · 中文 README

**给安全研究者用的 AI 自主渗透测试系统，自动复核漏洞真伪**

Go 后端 + Next.js 前端 + PostgreSQL 的自主渗透测试平台：agent 探索资产并执行扫描任务，仪表盘展示 Token 消耗、执行过程、探索链路与资产覆盖图。在 ARTEX 基础上加入漏洞 AI 审核层，按 ai-audit 判定规范（12 类真假判据、差分硬证据、匿名闸/认钥闸）对每条发现自动复核并回写结论，集成 clown-src 证据状态机与 src-hunter 案例库。支持 ScopeSentry 资产同步、流量录制、人在环路审批、备份迁移与升级回滚脚本。部署提供 Docker Compose、一键脚本、预编译二进制与源码编译多种方式，探索需配置 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 漏洞 AI 审核层：按 ai-audit 规范（12 类判据、差分硬证据）自动复核真伪
- 集成 clown-src 证据状态机与 src-hunter 案例库
- agent 探索链路可视化、流量录制与拦截审批（人在环路）
- 支持 ScopeSentry 资产同步与升级前自动回滚快照

## 适用场景

- 自动化对授权目标执行渗透测试并复核漏洞真伪
- bug bounty 项目中降低误报筛选成本
- 从 ScopeSentry 导入资产后由 agent 继续探索测试
- 团队内集中管理渗透任务的审批与审计记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AI 自主渗透测试系统（Go 后端 + Next.js 前端）
> L97: > 依赖数据库 **PostgreSQL**；探索需配置 **LLM**（`ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`，也可在 UI 里配）。

## 星数曲线

```mermaid
xychart-beta
    title "milo-reno/ARTEX-Reno 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-16 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0e225a7b4a48` · [字段定义](../../DATASET.md)*
