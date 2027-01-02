# FrankEmiro/rebel-company-open

⭐ 6 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/FrankEmiro/rebel-company-open) · [官网](https://cyberrebellion.site/en/rebel-company/) · 组织维护

**本地运行 AI 员工公司的编排桌面应用**

将本机上的 AI agent 会话（Claude Code、Codex、Antigravity CLI、经 OpenCode 的任意 OpenRouter 或本地模型）组织为带角色与持久记忆的"员工"，提供办公室/部门层级、任务看板、审批机制、加密密钥保管库（macOS Keychain/Windows DPAPI）、用量限额与用量仪表盘。数据以纯文件与每办公室一个 SQLite 文件保存在本机；无 npm 依赖，要求 Node 22.5+。许可为 PolyForm Shield 1.0.0，另有面向企业的 Pro 功能（团队/公司导出）逐步开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 员工为持久会话，自带记忆与固定笔记，空闲时不占进程
- 审批默认机制：雇佣、新工具与文件删除需用户批准，无可恢复回收站替代 rm
- Vault 加密管理 API 密钥，按办公室/员工授权
- 支持多 Claude 账户切换与 5 小时/周用量仪表盘

## 适用场景

- 把多个 AI agent 会话统一到一屏管理与协作
- 要求敏感操作经人工审批后执行的 agent 工作流
- 用订阅额度而非 API 计费跑多个 agent

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Hire AI employees that remember their job, talk to each other, ask before they act — and cost nothing while they wa
> L33: It turns AI agent sessions (Claude Code, Codex, Antigravity, or any OpenRouter or local model through OpenCode) int
> L46: |🛡️ **Safe by default**|Nobody changes their own permissions. Hiring, new tools and file deletion go through **your

## 星数曲线

```mermaid
xychart-beta
    title "FrankEmiro/rebel-company-open 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-23 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `56ef636a18bf` · [字段定义](../../DATASET.md)*
