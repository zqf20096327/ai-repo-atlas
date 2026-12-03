# Hainrixz/whatsapp-closer-agentkit

⭐ 44 · Python · MIT · 推送 2026-10-25 · [GitHub](https://github.com/Hainrixz/whatsapp-closer-agentkit) · [官网](https://hainrixz.github.io/whatsapp-closer-agentkit/) · 个人维护

**供 Claude Code 按蓝图逐步构建 WhatsApp 销售 closer agent 的指令包**

这不是可运行的应用，而是一套 Claude Code 蓝图：克隆后在目录内运行 /start，Claude 按十六个阶段文件在本机逐阶段写出代码。构建出的 agent 将 WhatsApp 聊天按六步流程处理：取上下文、意图判定与线索评分、按 playbook 回应异议并给出可约时段、Google Calendar 日程、写入 Supabase CRM、必要时转人工。默认为草稿模式，外发动作需逐项确认；附 23 项离线检查的审计脚本与 JSON Schema 契约、30 条固定依赖版本。需 Python >=3.11,<3.15 与 Anthropic API key，部署目标为本地或 Railway。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十六阶段蓝图文件，由 Claude Code 在用户机器上逐步生成代码
- 默认 borrador 草稿模式：发消息、建日程、写 CRM 均需显式确认
- 支持 Meta Cloud API 与 Zernio 两种 WhatsApp 接入及离线 demo 传输
- auditar.py 门禁：23 项离线机械检查，输出 pass/fail/parcial

## 适用场景

- 为销售团队搭建自动评分、约时间、写 CRM 的 WhatsApp 应答 agent
- 在本地或 Railway 上部署一个带草稿审核队列的消息处理服务
- 用 playbook 积累未覆盖的客户异议并迭代话术

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: **Adentro no hay código que corras.** No hay `agente/`, no hay servidor, no hay `pip install`
> L24: Lo que se envía son instrucciones, contratos, pruebas y una compuerta. Se clona, se abre Claude
> L25: Code adentro de la carpeta, y se corre `/start`. Claude lee el blueprint fase por fase y

## 星数曲线

```mermaid
xychart-beta
    title "Hainrixz/whatsapp-closer-agentkit 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-02", "2026-12-03"]
    y-axis "stars" 37 --> 45
    line [39, 40, 38, 41, 42, 43, 44, 44]
```

2026-10-31 39 → 2026-12-03 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e3d0a8e60c01` · [字段定义](../../DATASET.md)*
