# soyenriquerocha/whatsapp-agentkit

⭐ 605 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/whatsapp-agentkit) · [官网](https://soyenriquerocha.github.io/whatsapp-agentkit/) · 个人维护

**用 Claude Code 30 分钟内为中小企业生成 WhatsApp 客服 agent**

一套以指令系统形式分发的脚手架：用户克隆仓库后运行 start.sh，再由 Claude Code 执行 /build-agent 命令，分五阶段完成环境检查、对业务做 10 个问题的访谈、生成完整项目代码（FastAPI 服务器、WhatsApp 连接、每客户记忆、人设 prompt）、终端内测试并部署到 Railway。面向不写代码的商家，README 为西班牙语，面向拉美用户。限制：agent 仅生成对话，不自动执行日历、扣库存、收款等操作；主接触模型为 Claude 系列，需 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code 五阶段流程：环境检查→访谈→生成代码→终端测试→部署
- 支持 Zernio 或 Meta Cloud API 两种 WhatsApp 接入方式，适配器模式可切换
- webhook 立即确认 + 后台处理、事件 ID 去重、HMAC-SHA256 签名校验
- 每客户独立会话历史，数据全部运行在用户自有基础设施

## 适用场景

- 给餐厅或诊所配一个自动回复菜单和预约的 WhatsApp 客服
- 不写代码的情况下为线上商店接入 WhatsApp 订单咨询
- 用自然语言让 Claude Code 调整 agent 语气或迁移 WhatsApp 服务商

## 场景标签

`聊天机器人` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: No es una plantilla que copias y adaptas. Es un sistema de instrucciones que Claude Code
> L22: prompt que le da personalidad.
> L256: |IA|Claude (`claude-sonnet-5-5` por default)|Genera las respuestas|

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/whatsapp-agentkit 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 590 --> 606
    line [591, 592, 593, 594, 596, 598, 602, 605, 605]
```

2026-12-12 591 → 2027-01-02 605（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ec639917258e` · [字段定义](../../DATASET.md)*
