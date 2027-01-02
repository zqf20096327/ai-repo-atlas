# Coff0xc/AutoRedTeam-Orchestrator

⭐ 280 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Coff0xc/AutoRedTeam-Orchestrator) · [官网](https://github.com/Coff0xc/AutoRedTeam-Orchestrator/releases/tag/v4.1.0) · 个人维护

**本地 MCP/AI 攻击面审计与授权测试取证工具**

面向自有项目的 MCP/AI 攻击面审计工具：读取代码、AI 客户端配置与指令文件，按文件和行号输出发现项（SARIF 格式），离线对照 OWASP MCP Top 10 映射。另一条循环是授权测试：通过 YAML 会话文件让人类与模型共享 plan→recon→detect→verify→export 流程，发现项须经外部验证获得凭据才标记 confirmed，并输出 confirmation-rate 评分卡。权限分 safe/scan/active-lab/full 四级，另有 API key 认证开关；Python 3.10+，pip/pipx/uvx 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线 OWASP MCP Top 10 映射（autort ai-surface ledger）
- 四级权限白名单（safe 30 至 full 153 条目）与 API key 认证开关
- 发现项须凭验证回执（vuln_verifier/OOB 回调等）才标记 confirmed
- CLI、MCP 编辑器服务器、Python SDK 三种入口共享同一允许清单

## 适用场景

- 审计自有代码与 MCP 客户端配置中的攻击面
- 在授权范围内做带取证记录的安全测试
- CI 中以 SARIF 基线做攻击面漂移检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Two loops, one allowlist. The default is a local MCP/AI attack-surface audit: you point it at your own code, your AI
> L60: |Editor server|`autoredteam-mcp --stdio`|Start at `safe`|
> L150: MCP tools: `engage_init`, `engage_status`, `engage_next` (safe), `engage_run` (scan). A model that only has `safe`

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/AutoRedTeam-Orchestrator 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 272 --> 281
    line [273, 274, 275, 276, 277, 278, 279, 280, 279, 280, 280]
```

2026-12-04 273 → 2027-01-02 280（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 low · 依据 README sha `ca2f4c59297b` · [字段定义](../../DATASET.md)*
