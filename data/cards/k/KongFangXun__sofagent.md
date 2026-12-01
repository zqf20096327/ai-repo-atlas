# KongFangXun/sofagent

⭐ 56 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/KongFangXun/sofagent) · [官网](https://www.npmjs.com/package/@sofagent/audit) · 个人维护 · 中文 README

**给 AI coding agent 加治理与审计的 FDE Harness 层**

sofagent 定位为嵌入既有 Agent（DSH/OpenClaw 等）与模型层之间的开源治理层：进场把业务判断写成文件（workflow、本体数据、AI 节点交付物），离场后按这些文件对 Agent 的每次变更做审计。提供 28 条审计规则（默认 17 条）、HMAC 证据链、快照回滚、104 个 MCP 工具，以及 git hook、Skill、MCP、CLI、Dashboard 五种分发形态。MIT 协议，处于阿尔法阶段，不承诺接口稳定；默认配置非 fail-closed，README 建议企业场景加 CI 兜底。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 28 条 codified 审计规则（密钥/越界/注入/权限/后门），违规当场拦截
- 防篡改 HMAC 证据链，--verify-chain 可离线复算链完整性
- 自动快照回溯，出事可回滚到任意快照
- 104 个 MCP 工具 + 12 插件，按宿主平台分四档注入强度

## 适用场景

- 给已有 coding Agent 加提交纪律：守规矩、留痕、可回溯
- 一人公司/小企业部署 AI 节点时把岗位判断冻结成交付物
- 对 AI 产出的 commit 做密钥泄漏与越界编辑审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L29: **开源 FDE Harness 层**（Harness = 「缰绳」，套住 Agent 的治理层；FDE = Forward Deployed Engineer 前线部署工程师，详见〈什么是 FDE Harness〉）——嵌在成
> L145: - **审计兜底平台无关**——`sofagent audit --install-hook` 走 git hook，任何档位每次 commit 都自动审计（默认启用 17 条；完整 28 条只认 `.sofagent/conf

## 星数曲线

```mermaid
xychart-beta
    title "KongFangXun/sofagent 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-01"]
    y-axis "stars" 53 --> 57
    line [55, 54, 55, 56, 56]
```

2026-10-29 55 → 2026-12-01 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `cf34530d0ef6` · [字段定义](../../DATASET.md)*
