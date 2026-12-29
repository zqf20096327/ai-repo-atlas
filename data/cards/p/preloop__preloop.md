# preloop/preloop

⭐ 105 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/preloop/preloop) · [官网](https://preloop.ai) · 组织维护

**AI 代理的控制平面：治理工具与模型调用**

位于 AI 代理与其工具、模型之间的治理服务：发现机器上已有的代理并将其流量接入网关，为每次模型调用做归属与记账，按 YAML+CEL 规则对工具调用进行允许、拒绝或挂起审批，审批请求可送达手机、Slack、邮件等渠道。另提供 Flows 自动化，在 issue、PR、webhook 或定时事件触发时运行代理并产出可审查的 PR。Apache 2.0，可 Docker Compose 或 Helm 自托管，无需 SDK 或修改代理代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Gemini 兼容网关，按代理、会话、API key 或 flow 归属模型调用
- MCP 防火墙：YAML+CEL 规则允许/拒绝/挂起任意工具调用，含只读放行、写入审批
- 人审渠道覆盖手机、手表、Slack、Mattermost、Teams、邮件、webhook 与 CLI
- 25 个 flow 预设：PR 审查、issue 实现、CI 修复、SBOM 校验等

## 适用场景

- 为团队中所有 AI 代理统一设置工具权限与预算上限
- 对高风险命令（如部署）挂起人工审批后再放行
- 让代理自动处理 issue 并以 PR 形式交付工作成果
- 自托管环境下留存可导出的哈希链审计记录

## 场景标签

`模型网关` `LLM 可观测性` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: **The open-source AI agent control plane and software factory.**
> L14: Preloop sits between your AI agents and the tools and models they use. You see what each agent does and what it cos

## 星数曲线

```mermaid
xychart-beta
    title "preloop/preloop 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-28", "2026-12-29"]
    y-axis "stars" 96 --> 109
    line [97, 98, 97, 108, 105, 104, 102, 103, 104, 105, 105]
```

2026-11-30 97 → 2026-12-29 105（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3ef65dc42dcc` · [字段定义](../../DATASET.md)*
