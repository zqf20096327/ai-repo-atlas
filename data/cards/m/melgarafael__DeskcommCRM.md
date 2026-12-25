# melgarafael/DeskcommCRM

⭐ 5,813 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**自托管开源 CRM：AI 代理经 WhatsApp 接待、资格审核并成交客户**

基于 Next.js + Supabase 的自托管销售 CRM，核心机制是连接 WhatsApp（经 WAHA）后由 AI 代理完成接待、资格审核与销售对话，配套销售漏斗与收件箱；安装器自动生成密钥、建库、配 HTTPS 并以 Docker 镜像部署，无需手动装 Node 或编译；支持多租户、MCP、LGPD 合规与幂等安装/自动更新代理。需自备 Supabase 数据库与 OpenRouter/Anthropic/OpenAI 密钥，推荐 4GB RAM VPS。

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

- AI 代理在 WhatsApp 上接待、资格审核与销售（WAHA 接入）
- 一键 VPS 安装器：自动装 Docker、生成密钥、HTTPS、幂等可重跑
- 屏幕内自动更新代理：自动备份、失败回滚、可设维护窗口
- 为 Claude Code/Codex/Cursor/OpenCode/Antigravity 内置安装指导技能

## 适用场景

- 用聊天渠道销售的业务在自托管 CRM 中由 AI 代理接待客户
- 在 VPS 上一条命令部署带 WhatsApp 的完整销售系统
- 让编程助手（如 Claude Code）引导完成安装与调优

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L84: |**VPS com Docker**|HostGator (parceria; link de afiliado) — ou qualquer VPS com Docker. 4 GB de RAM recomendados|
> L87: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5523 --> 5839
    line [5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764, 5770, 5778, 5781, 5789, 5791, 5798, 5813]
```

2026-11-26 5,549 → 2026-12-25 5,813（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c912b5886f6a` · [字段定义](../../DATASET.md)*
