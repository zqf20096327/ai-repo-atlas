# KongFangXun/sofagent-archive

⭐ 59 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/KongFangXun/sofagent-archive) · [官网](https://www.npmjs.com/package/@sofagent/audit) · 个人维护 · 中文 README

**给 AI coding agent 加治理层的 FDE Harness：审计每次变更**

sofagent 定位为嵌在成熟 Agent（DSH/OpenClaw/WorkBuddy）与模型层之间的治理层，不造 Agent。进场把业务判断写成文件（workflow/本体数据/AI 节点），离场后按文件对每次变更审计：28 条审计规则（默认 17 条）、HMAC 证据链、自动快照回滚、104 个 MCP 工具、12 款插件。约束按宿主分档注入，审计兜底走 git hook 平台无关。本仓已归档冻结于 v1.9.0，仅安全修复，现行版本在新主仓。Node.js ≥18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 28 条审计规则（密钥/越界/注入/权限/后门），commit 时违规拦截
- 104 个 MCP tool 与 12 款插件，22 条规则基于 git diff 本地生效零 token
- HMAC 证据链离线复算 + 自动快照回滚
- 五种形态分发：FDE 插件/Skill/MCP/CLI/Dashboard

## 适用场景

- 企业设备上给 AI 数字员工的代码变更加审计与留痕
- 零配置审计任意 git 仓库最近一次 commit 的密钥泄漏
- 出事后按快照回滚 AI 的改动并导出证据链
- 借鉴 FDE Harness 架构设计自己的 Agent 治理层

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L31: **开源 FDE Harness 层**（Harness = 「缰绳」，套住 Agent 的治理层；FDE = Forward Deployed Engineer 前线部署工程师，详见〈什么是 FDE Harness〉）——嵌在成
> L107: - 🔧 **工具与能力面：104 个 MCP tool + 证据分档**——28 条规则中 22 条基于 git diff（本地生效、零 token）、4 条 hybrid（diff + Agent 日志）、1 条 filesy
> L139: |**深度结合**|DeepSeek Harness|✅ **逐工具调用可拦**|7 款原子 `cordis-plugin-sofagent-*` 挂进运行时（另有 1 款聚合可选）——`tools/pre-execute` 等

## 星数曲线

```mermaid
xychart-beta
    title "KongFangXun/sofagent-archive 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-31 58 → 2027-01-02 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea899b3db964` · [字段定义](../../DATASET.md)*
