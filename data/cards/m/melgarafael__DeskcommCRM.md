# melgarafael/DeskcommCRM

⭐ 5,905 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**开源自托管 AI 销售 CRM：AI 代理在 WhatsApp 上接待与销售**

面向通过聊天销售的商业用户，将 AI 客服/销售代理嵌入自托管 CRM：代理在 WhatsApp（经 WAHA 网关）接待、资质筛选并推进销售，配套销售漏斗、收件箱与 WHEN/IF/THEN 自动化。技术栈为 Next.js/TypeScript/Supabase，MIT 许可，声明多租户、MCP-ready 与 LGPD 合规。提供一键 VPS 安装器（自动装 Docker、生成密钥、配置 HTTPS 与更新代理）、ARM64 镜像、屏幕内更新流程及面向 Claude Code 等助手的安装向导。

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

- AI 代理通过 WhatsApp（WAHA）接待、资质筛选并完成销售
- 一键 VPS 安装器：自动装 Docker、生成密钥、HTTPS、幂等重装
- 屏幕内更新：自动备份数据库、失败回滚镜像、可设维护时间窗
- 提供 Claude Code/Codex/Cursor 等 AI 助手的安装与使用向导

## 适用场景

- 把 WhatsApp 客服与销售交给 AI 代理托管，数据自持
- 寻找 Kommo/Octadesk/Intercom 的开源替代方案
- 在 VPS 上一条命令部署带 AI 客服的 CRM 并保持自动更新

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L95: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5629 --> 5920
    line [5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764, 5770, 5778, 5781, 5789, 5791, 5798, 5813, 5819, 5833, 5842, 5864, 5878, 5896, 5896]
```

2026-12-04 5,653 → 2027-01-02 5,896（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e0291ee52ae5` · [字段定义](../../DATASET.md)*
