# soyenriquerocha/whatsapp-closer-agentkit

⭐ 45 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/whatsapp-closer-agentkit) · [官网](https://soyenriquerocha.github.io/whatsapp-closer-agentkit/) · 个人维护

**给 Claude Code 用户的 WhatsApp 销售跟进 agent 构建蓝图**

该仓库不提供可直接运行的应用，而是一套供 Claude Code 逐步执行的建筑指令：16 个阶段文件、30 个固定版本号、JSON Schema 输入输出契约，以及 23 项离线检查的审计门（auditar.py）。构建出的 agent 依次完成消息接收、意图与资格判定、按 playbook 回应异议、Google Calendar 预约、写 CRM（Supabase）、转人工六步；默认 borrador 模式下对外写操作需人工确认。提供 11 个斜杠命令与本地/Railway 两种部署位置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个阶段 blueprint 文件由 Claude Code 逐步生成本机代码
- 默认 borrador 模式：对外发消息/写日程/写 CRM 均需显式确认
- auditar.py 审计门：23 项检查不联网、不读密钥，输出 pass/fail/parcial
- 支持 meta 与 zernio 两种 WhatsApp 通道及无凭据 demo 模式

## 适用场景

- 让夜间进入的 WhatsApp 咨询被即时资格判定与回复
- 把每次对话的阶段与下一步自动写入 CRM
- 从对话中收集 playbook 未覆盖的新异议以扩充回应库

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: ## Esto no es una aplicación
> L24: Lo que se envía son instrucciones, contratos, pruebas y una compuerta. Se clona, se abre Claude
> L50: |`blueprint/`|dieciséis archivos, uno por fase. Cada paso trae Objetivo, Hacé esto, Tenés que ver, Si falla|

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/whatsapp-closer-agentkit 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-12 45 → 2026-12-25 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 low · 依据 README sha `52a40682745f` · [字段定义](../../DATASET.md)*
