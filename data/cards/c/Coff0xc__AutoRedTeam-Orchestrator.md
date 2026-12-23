# Coff0xc/AutoRedTeam-Orchestrator

⭐ 279 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Coff0xc/AutoRedTeam-Orchestrator) · [官网](https://github.com/Coff0xc/AutoRedTeam-Orchestrator/releases/tag/v4.1.0) · 个人维护

**面向开发者/安全团队的本地 MCP/AI 攻击面审计与授权测试证据门**

Python 编写的 CLI/MCP 服务器双形态安全工具，含两个循环：默认是对自身代码、AI 客户端配置或指令文件的本地 MCP/AI 攻击面审计，解析 Python 源码但不导入不调用，输出带文件与行号的发现（SARIF），并对照 OWASP MCP Top 10 离线清单；另一循环是授权测试，人工与模型共享同一 YAML 步骤文件（plan→recon→detect→verify→export），发现须经外部验证（verifier/OOB/人工复核）并留存请求/响应凭据才标记为已确认。通过 safe/scan/active-lab/full 四级权限白名单与 API key 控制工具可用性；pip/pipx/uvx 安装，Python 3.10+；beta 状态，'sandbox' 设置仅为记录注释，非容器或 OS 边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 MCP/AI 攻击面审计，输出带文件与行号的 SARIF 发现
- OWASP MCP Top 10 离线映射（autort ai-surface ledger）
- 四级权限白名单（safe/scan/active-lab/full，共 153 条目）加 API key 双开关
- 发现须经 verifier/OOB 回调/人工复核并留存凭据才确认，同一执行哈希重复三次即停

## 适用场景

- 审计自己项目的 MCP 处理器与 AI 客户端配置，生成 SARIF 基线做 CI 漂移门禁
- 在授权范围内对本地 Juice Shop 实验容器跑侦察-检测-验证流程并导出评分卡
- 让模型通过 MCP 只读规划下一步，同时程序保留权限、证据与记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Two loops, one allowlist. The default is a local MCP/AI attack-surface audit: you point it at your own code, your AI
> L148: MCP tools: `engage_init`, `engage_status`, `engage_next` (safe), `engage_run` (scan). A model that only has `safe`

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/AutoRedTeam-Orchestrator 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 271 --> 280
    line [272, 273, 272, 273, 274, 275, 276, 277, 278, 279]
```

2026-11-24 272 → 2026-12-23 279（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `54fef3129543` · [字段定义](../../DATASET.md)*
