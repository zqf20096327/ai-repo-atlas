# melgarafael/DeskcommCRM

⭐ 5,770 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/melgarafael/DeskcommCRM) · [官网](https://deskcomm.com.br) · 个人维护

**自托管开源 CRM：内嵌 AI 代理经 WhatsApp 接待并销售**

面向以聊天方式销售的商家，提供可自托管的开源 CRM：AI 代理在 WhatsApp 上接待、资格筛选与销售，配销售漏斗与收件箱，支持多租户与 LGPD 合规，并宣称是 Kommo、Octadesk、Intercom 的开源替代。技术栈为 Next.js/TypeScript/Supabase，MIT 许可。主安装路径是 VPS 上运行 setup-kit 脚本：git clone 后执行 install.sh，应用以预构建镜像交付，不需装 Node 或编译；缺 Docker 时安装器自动安装。更新支持界面内一键回滚或终端脚本，带数据库备份与维护时间窗。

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

- AI 代理在 WhatsApp 上接待、资格筛选与销售（经 WAHA 接入）
- 一键 VPS 安装脚本：预构建镜像、幂等、自动装 Docker、自动 HTTPS
- 支持 OpenRouter/Anthropic/OpenAI 三种模型密钥，安装时可选择
- 界面内更新代理：自动备份、失败自动回滚、可设维护时间窗

## 适用场景

- 把 WhatsApp 客服与销售流程搬进自托管 CRM
- 为多个客户/业务线做多租户聊天销售管理
- 在 VPS 上用一条命令部署完整 CRM + WhatsApp + 数据库栈
- 用 Claude Code 等 AI 助手引导完成安装与配置

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **Agentes de IA que atendem, qualificam e vendem no WhatsApp — dentro de um CRM open source rodando no seu servidor.
> L85: |**IA**|Uma chave de **OpenRouter**, **Anthropic** ou **OpenAI** — o instalador pergunta qual você quer|
> L75: É isso. **Você não instala Node, nem pnpm, nem compila nada** — a imagem do app já vem pronta.

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/DeskcommCRM 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5440 --> 5793
    line [5469, 5490, 5500, 5510, 5519, 5530, 5549, 5574, 5595, 5604, 5610, 5625, 5636, 5653, 5662, 5673, 5682, 5691, 5714, 5717, 5726, 5735, 5744, 5752, 5756, 5764]
```

2026-11-19 5,469 → 2026-12-18 5,764（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c3bc4cf3c828` · [字段定义](../../DATASET.md)*
