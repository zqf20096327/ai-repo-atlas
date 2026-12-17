# Coff0xc/AutoRedTeam-Orchestrator

⭐ 278 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Coff0xc/AutoRedTeam-Orchestrator) · [官网](https://github.com/Coff0xc/AutoRedTeam-Orchestrator/releases/tag/v4.1.0) · 个人维护

**给安全团队做本地 MCP/AI 攻击面审计与授权测试取证的工具**

以 CLI、MCP server（autoredteam-mcp --stdio）和 Python SDK 三种入口运行的本地审计与授权红队编排工具：默认 safe 级别只读取自己的代码、AI 客户端配置或指令文件，输出带文件与行号的发现结果（SARIF 格式），并提供 OWASP MCP Top 10 离线映射。授权交战流程按 plan/recon/detect/verify/export 共享步骤，发现结果需经外部验证并保存请求/响应凭据才算确认，同一执行哈希重复三次即停止循环。四级权限白名单（safe/scan/active-lab/full，共 153 条目）控制模型可用工具，API key 模式默认 strict。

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

- 四级权限白名单控制 MCP 工具注册与调用（153 条目）
- 发现结果需外部验证凭据方可标记 confirmed，输出 scorecard 与 confirmation_rate
- OWASP MCP Top 10 离线映射（MCP08 为缺口）
- SARIF 输出与 ai-surface diff 基线漂移检查

## 适用场景

- 审计自己项目的 MCP/AI 攻击面并接入 CI 门禁
- 在授权测试中让人与模型共享同一份交战计划文件
- 对 AI 客户端配置做只读本地扫描并导出发现结果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Two loops, one allowlist. The default is a local MCP/AI attack-surface audit: you point it at your own code, your AI
> L26: - `autort ai-surface ledger` is the offline OWASP MCP Top 10 map. MCP08 is a gap. MCP02 is partial: this server rec
> L148: MCP tools: `engage_init`, `engage_status`, `engage_next` (safe), `engage_run` (scan). A model that only has `safe`

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/AutoRedTeam-Orchestrator 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 269 --> 279
    line [270, 271, 272, 273, 272, 273, 274, 275, 276, 277, 278, 278]
```

2026-11-18 270 → 2026-12-17 278（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `63b6105afb73` · [字段定义](../../DATASET.md)*
