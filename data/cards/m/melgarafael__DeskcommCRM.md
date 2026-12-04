# melgarafael/DeskcommCRM

⭐ 5,653 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**自托管开源 CRM：AI 代理经 WhatsApp 接待、跟进与成交客户**

面向以聊天渠道销售的企业，提供部署在自己服务器上的 CRM：AI 代理在 WhatsApp 上接待客户并进行销售，配套销售漏斗、收件箱、自动化规则（QUANDO/SE/ENTÃO）与指标分析。WhatsApp 连接依赖 WAHA（QR code 接入，支持 NOWEB 镜像），数据存于 Supabase（云或同机自托管），AI 侧需自备 OpenRouter/Anthropic/OpenAI 密钥。通过 hostgator-setup-kit 脚本一键安装，无需手动装 Node 或编译；更新走界面按钮或 update.sh，自动备份数据库并支持维护时间窗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理在 WhatsApp 内接待、资格审核与销售，QR code 接入
- 一键 VPS 安装脚本：生成密钥、建库、HTTPS、幂等可重复执行
- 界面内一键更新：自动备份数据库、失败自动回滚镜像、维护时间窗
- 多租户、MCP-ready、LGPD 合规声明（MIT 许可）

## 适用场景

- 把 WhatsApp 客服与销售流程放进自有服务器的 CRM
- 用 AI 代理自动接待、跟进 WhatsApp 上的潜在客户
- 替代按月付费的聊天销售类 SaaS，数据自主掌控

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L82: |**VPS com Docker**|HostGator (parceria) — ou qualquer VPS com Docker. 4 GB de RAM recomendados|
> L85: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4751 --> 5735
    line [5000, 5030, 4833, 5278, 5331, 5357, 5389, 5404, 5412, 5420, 5438, 5457, 5469, 5490, 5500, 5510, 5519, 5530, 5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653]
```

2026-11-01 5,000 → 2026-12-04 5,653（+653）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9eea1bf076f0` · [字段定义](../../DATASET.md)*
