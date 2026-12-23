# melgarafael/DeskcommCRM

⭐ 5,791 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**面向聊天销售业务的自托管开源 CRM，内置 AI 代理与 WhatsApp 接入**

基于 Next.js + TypeScript + Supabase 的自托管 CRM，AI 代理在 WhatsApp 上接待、资格筛选与销售，数据保存在用户自己的服务器。提供 VPS 一键安装脚本（自动安装 Docker、生成密钥、配置 HTTPS 与数据库 schema），支持多租户、MCP、LGPD 合规，并内置屏幕更新代理与维护窗口机制。亦提供供 Claude Code 等 AI 编码助手使用的安装指导文件。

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

- AI 代理通过 WhatsApp 接待、资格筛选与销售，WhatsApp 经 WAHA 以 QR code 连接
- hostgator-setup-kit 安装器：单命令部署完整栈，幂等可重复运行
- OpenRouter / Anthropic / OpenAI 三种模型密钥可选
- 内置更新代理：界面触发升级、自动数据库备份、失败回滚、维护窗口调度

## 适用场景

- 通过 WhatsApp 聊天渠道销售并管理客户线索
- 自托管 CRM 以掌握自有客户数据
- 按行业/客户群搭建多租户聊天销售系统

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L8: **Sem mensalidade, sem feature travada, seus dados com você. A alternativa aberta a Kommo, Octadesk e Intercom.**
> L87: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5492 --> 5818
    line [5519, 5530, 5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764, 5770, 5778, 5781, 5789, 5791]
```

2026-11-24 5,519 → 2026-12-23 5,791（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6f832b084db6` · [字段定义](../../DATASET.md)*
