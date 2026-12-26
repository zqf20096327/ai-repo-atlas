# melgarafael/DeskcommCRM

⭐ 5,819 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**自托管开源 CRM，内嵌 AI 代理经 WhatsApp 接待与销售**

以 Next.js/TypeScript/Supabase 构建的自托管 CRM，核心机制为在 WhatsApp 渠道（经 WAHA 连接）中运行 AI 代理，执行接待、资格判定与销售对话，配合销售漏斗与自动化规则（WHEN/IF/THEN，由 cron 驱动）。安装以 VPS 上的 shell 脚本为主路径，使用预构建镜像，无需手动装 Node 或编译；支持外部 Supabase 或同机部署两种数据库方式，多租户，面向按聊天销售的企业。自述为 Kommo、Octadesk、Intercom 的开源替代，遵循 LGPD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理在 WhatsApp 内完成接待、资格判定与销售
- 一键安装脚本生成密钥、建库、起栈并自动配置 HTTPS
- 界面内更新代理：自动备份、失败回滚到上一镜像、支持维护时间窗
- 支持 ARM64（如 Oracle Ampere A1）与 Hostinger/Coolify/Dokploy/CapRover 等环境

## 适用场景

- 把 WhatsApp 咨询交给 AI 代理自动接待并推进成交
- 自托管 CRM 管理销售漏斗与客户数据
- 为不同行业客户批量搭建带 AI 客服的聊天销售系统

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L87: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|
> L145: O repositório traz **guias do assistente** que carregam sozinhos no Claude Code, Codex, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5550 --> 5843
    line [5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764, 5770, 5778, 5781, 5789, 5791, 5798, 5813, 5819]
```

2026-11-27 5,574 → 2026-12-26 5,819（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3501ee2fc7eb` · [字段定义](../../DATASET.md)*
