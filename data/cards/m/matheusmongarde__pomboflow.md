# matheusmongarde/pomboflow

⭐ 19 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/matheusmongarde/pomboflow) · 个人维护

**给个人与小型企业的开源邮件 CRM：收件箱、漏斗、群发与自动化**

运行在本地电脑或 VPS 上的邮件 CRM，数据存于本机 SQLite。功能包括 IMAP 收件箱、拖拽式漏斗看板、按小时限速的群发、流程图自动化、HTML 模板编辑与发送状态报告；支持用现有 SMTP 或在 VPS 自建邮件服务器（含 SPF/DKIM/DMARC 配置向导）。AI 功能默认关闭，可选 Claude/多家 API 或本地模型，覆盖草稿撰写、翻译与自动处理收件箱的 Piloto。提供 API（兼容 Resend SDK）、MCP 接入与 webhooks。安装前要求完成关注/加星等'过路费'清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持自建邮件服务器并引导配置 SPF/DKIM/DMARC/MX 记录
- API 兼容 Resend SDK，并提供 MCP 接入供 AI 客户端调用
- Piloto AI 可读取、分类收件箱并准备/发送回复，带撤销等待与禁止操作清单
- 默认训练模式：无需真实发送即可试用全部功能

## 适用场景

- 把现有邮箱变成带漏斗与自动化的客户管理工具
- 在 VPS 上用自有域名收发邮件并管理多个地址
- 用 AI 辅助撰写邮件草稿与翻译
- 通过自动化流程对接其他系统的 webhook

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L58: CRM de e-mail para qualquer negócio. Você usa a conta que já tem (SMTP) ou monta o próprio servidor numa VPS, com q
> L69: - **IA opcional**, desligada por padrão: Claude com a sua chave ou um modelo local.
> L175: Desligada por padrão. Com o Claude, o texto da conversa sai da sua máquina e vai para a Anthropic; o Opus 5.6 exig

## 星数曲线

```mermaid
xychart-beta
    title "matheusmongarde/pomboflow 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 18
    line [7, 9, 10, 12, 14, 17, 17]
```

2026-12-26 7 → 2027-01-02 17（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `11d39296b480` · [字段定义](../../DATASET.md)*
