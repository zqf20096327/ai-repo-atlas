# melgarafael/DeskcommCRM

⭐ 5,691 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**开源 AI 销售 CRM：WhatsApp 上由 AI 代理接待、 qualify、成单，自托管**

自托管的开源 CRM，核心是运行在 WhatsApp 上的 AI 销售代理（接待、资格审核、销售），销售漏斗、收件箱与自动化规则（QUANDO/SE/ENTÃO）内置于同一系统。技术栈为 Next.js + TypeScript + Supabase，通过 WAHA 连接 WhatsApp，MCP 就绪、多租户、面向 LGPD 合规。提供 HostGator 合作的一键 VPS 安装脚本（免装 Node、无编译，Docker 缺失时自动安装），支持 ARM64，附界面内自动更新代理与数据库备份回滚机制，以及供 Claude Code/Codex/Cursor 等加载的安装助手指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WhatsApp AI 代理：接待、qualify、销售，经 WAHA 接入
- 一键 VPS 安装脚本：自动装 Docker、生成密钥、HTTPS，免编译
- 界面内自动更新代理：自动备份、失败自动回滚、可设维护窗口
- 多租户、MCP-ready、LGPD 合规，MIT 许可

## 适用场景

- 通过 WhatsApp 聊天渠道卖货的商家自建客服销售系统
- 替代闭源 SaaS CRM 并将数据保留在自己服务器
- 在 Claude Code/Cursor 等 AI 助手中一键完成 VPS 部署

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L85: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5238 --> 5722
    line [5278, 5331, 5357, 5389, 5404, 5412, 5420, 5438, 5457, 5469, 5490, 5500, 5510, 5519, 5530, 5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5682]
```

2026-11-08 5,278 → 2026-12-08 5,682（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `278aaeac3213` · [字段定义](../../DATASET.md)*
