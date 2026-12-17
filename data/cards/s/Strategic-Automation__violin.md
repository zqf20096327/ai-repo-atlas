# Strategic-Automation/violin

⭐ 176 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Strategic-Automation/violin) · [官网](https://strategic-automation.github.io/violin/) · 组织维护

**给 Hermes Agent 用的受监督渗透测试配置档案**

Hermes-native 的 agentic 渗透测试 profile，覆盖从侦察到安全利用验证再到报告的授权测试流程。通过 Hermes 内置工具集运行 48 个路由 playbook、8 个路由技能，目标命令必须经过 violin_guard 插件边界执行；支持范围审批、PTT 任务、假设管理、签名的执行凭据绑定发现项，并提供独立 CLI 做发布检查与诊断。要求 Hermes Agent 0.21.5+、Kali/Parrot 环境与书面授权；模型与 provider 需在 Hermes 中自行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个路由 playbook 覆盖 web、身份、API、业务逻辑、LLM 安全、配置错误、网络服务
- violin_guard 插件强制目标命令经守卫边界执行，绑定签名执行凭据
- PTT 任务、假设、命令历史等会话状态跨上下文压缩持久化
- 内置基于 Docker 的 benchmark 与已知好/坏校准样本

## 适用场景

- 在书面授权范围内用 Hermes Agent 执行渗透测试流程
- 为 LLM 安全测试（提示注入、MCP）运行专门 playbook
- 复现和评分渗透测试 agent 的 benchmark 结果

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: Violin is a **Hermes-native agentic pentest profile** for supervised, authorised penetration tests — from reconnais
> L50:  Routed methodology A pentest orchestrator selects focused web, identity, API, business-logic, LLM-security, miscon
> L111: Violin does not select a model or provider. Configure those in Hermes. For a

## 星数曲线

```mermaid
xychart-beta
    title "Strategic-Automation/violin 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 169 --> 177
    line [170, 171, 173, 175, 176, 176]
```

2026-12-09 170 → 2026-12-17 176（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5b5ff32a20ac` · [字段定义](../../DATASET.md)*
