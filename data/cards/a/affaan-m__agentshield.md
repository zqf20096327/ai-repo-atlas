# affaan-m/agentshield

⭐ 1,583 · TypeScript · MIT · 推送 2026-10-18 · [GitHub](https://github.com/affaan-m/agentshield) · [官网](https://cerebralvalley.ai/e/claude-code-hackathon) · 个人维护

**AI agent 配置安全扫描器：审计 Claude Code 配置与 MCP 风险**

扫描 `.claude/` 目录的 CLI 安全审计工具，检测硬编码密钥、通配符权限、hook 命令注入、MCP 服务器风险（npx -y 自动安装、远程传输、明文密钥）与提示注入向量。268 条规则分 15 个模块，按严重度扣分输出 A-F 评级报告，识别到的防御配置仅列出不扣分；区分 active-runtime 与模板/示例来源的置信度标注。以 npm 包提供，另有 GitHub Action 与 GitHub App 形式，含供应链核验与包管理器加固检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 268 条规则 / 15 个模块，输出 A-F 评级与 0-100 分报告
- 密钥、权限、hook 注入、MCP 服务器、提示注入五类检测
- findings 携带 runtimeConfidence 区分活动配置与模板/示例
- 供应链核验（--supply-chain）与 npm/Yarn/pnpm 加固检查

## 适用场景

- 安装社区技能或接入 MCP 前审计我的 Claude Code 配置
- CI 中用 GitHub Action 拦截含密钥或危险权限的配置变更
- 核验仓库自带的 MCP 模板是否含风险定义

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Scans Claude Code setups for hardcoded secrets, permission misconfigs,
> L33: Developers install community skills, connect MCP servers, and configure hooks without any automated way to audit th

## 星数曲线

```mermaid
xychart-beta
    title "affaan-m/agentshield 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1450 --> 1595
    line [1462, 1470, 1480, 1484, 1490, 1496, 1512, 1518, 1519, 1523, 1529, 1531, 1533, 1540, 1541, 1543, 1544, 1546, 1549, 1552, 1556, 1561, 1565, 1567, 1582, 1583, 1583]
```

2026-12-03 1,462 → 2027-01-02 1,583（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 mid · 依据 README sha `18658907cb5f` · [字段定义](../../DATASET.md)*
