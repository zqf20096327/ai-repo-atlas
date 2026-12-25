# wufufu770/d2d

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wufufu770/d2d) · 个人维护 · 中文 README

**给授权渗透测试者的多 Agent 三环并行测试框架**

以 dsh 插件形态运行的自主渗透测试框架：discovery/deep/creative 三类 Agent 并行竞速，状态经图数据库黑板（LadybugDB）流转，含 Gate-V 分级验证闭环、出口治理（强制代理+scope 门控）、写面分级与 append-only 审计链。模型不写死厂商，各角色 primary/backup 由 model-policies.json 配置。仅限授权测试场景，install.sh 完成依赖与 systemd 单元部署，经 dsh Web UI 面板操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三环 Agent 并行竞速，共享图数据库黑板
- Gate-V 分级验证与 critical/high 双模型净室复核
- 出口治理：egress-gateway 强制代理 + scope/DNS 校验 + 审计链
- 模型不绑定厂商，按角色配置 primary/backup

## 适用场景

- 对自有资产或授权靶场执行自动化渗透测试
- SRC 漏洞挖掘中并行调度多 Agent 探索攻击面
- 需要出口代理管控与审计链的红队作业环境

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **三环并行自主渗透测试框架**——以 dsh（DeepSeek Harness）插件形态运行，编排多个 Agent 完成授权渗透测试：
> L12: - **三环竞速**：discovery / deep / creative 三类 Agent 并行，容量账本与唤醒预算隔离。

## 星数曲线

```mermaid
xychart-beta
    title "wufufu770/d2d 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-10", "2026-12-19", "2026-12-25"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-26 17 → 2026-12-25 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbfb247df28d` · [字段定义](../../DATASET.md)*
