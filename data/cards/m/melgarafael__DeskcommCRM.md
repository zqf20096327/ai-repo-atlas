# melgarafael/DeskcommCRM

⭐ 5,778 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**自托管开源 CRM，内置 AI 代理通过 WhatsApp 接待与销售**

基于 Next.js/TypeScript/Supabase 的自托管 CRM，AI 代理通过 WhatsApp（经 WAHA）接待、资格筛选并完成销售，支持多租户与 MCP。提供 VPS 一键安装脚本（不编译、自动装 Docker）、幂等的 install.sh、界面内自动更新与回滚机制，另为 Claude Code/Codex/Cursor 等助手提供安装指南。数据库用 Supabase 云端或同机自托管，需自备 OpenRouter/Anthropic/OpenAI 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理经 WAHA 在 WhatsApp 上接待、资格筛选、销售
- VPS 一键安装：无需装 Node/pnpm、不编译，缺 Docker 自动补装
- 界面内自动更新，失败自动回滚到上一镜像，支持维护时间窗
- 提供 Claude Code、Codex、Cursor、OpenCode、Antigravity 五个助手的安装指南

## 适用场景

- 以 WhatsApp 为主要销售渠道的企业自托管客服与销售 CRM
- 替代按月付费的商业聊天销售 CRM，数据留在自己服务器
- 让 AI 代理自动接待与筛选客户，人工跟进意向订单

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L85: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|
> L143: O repositório traz **guias do assistente** que carregam sozinhos no Claude Code, Codex, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5473 --> 5805
    line [5500, 5510, 5519, 5530, 5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764, 5770, 5778]
```

2026-11-21 5,500 → 2026-12-20 5,778（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `cf823be2e3f7` · [字段定义](../../DATASET.md)*
