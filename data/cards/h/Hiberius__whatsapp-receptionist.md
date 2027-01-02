# Hiberius/whatsapp-receptionist

⭐ 43 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hiberius/whatsapp-receptionist) · [官网](https://generationl.agency/?utm_source=github&utm_campaign=whatsapp-receptionist) · 组织维护

**给预约制小店的自托管 WhatsApp AI 接待机器人**

面向诊所、美容院、工作室等预约制商家的开源 WhatsApp AI 接待员：客户在聊天中约时间，应用读取营业时间与服务时长、查询 Google Calendar，提供最多三个空档并由代码锁定时段；紧急或要求人工的消息经固定规则前置筛后转人工接管。支持英语与意大利语、语音留言转录（ElevenLabs）、多租户（多商家独立号码与配置）、Stripe 月付。依赖 Node.js 22 与 Supabase，可部署于 Vercel 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天内预约：代码判定空档，数据库拒绝重复时段
- 固定规则前置筛查紧急/STOP/转人工消息，人工接管后助手静默
- 多租户：一套部署托管多个商家，各自号码与配置
- 支持 Vercel 或 Docker 部署，可无 Claude key 以固定规则运行

## 适用场景

- 诊所让客户在 WhatsApp 上自助预约就诊时间
- 美容院用机器人自动回复价格与营业时间咨询
- 代理机构为多个客户各开一个独立号码的接待机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  The open-source AI receptionist for WhatsApp
> L112: For version 0.3 we went through the whole code with Claude Opus 5.6, ran the app against a real database and fixed
> L153: 3. **Appointments go to code.** It reads the date, looks for free times and books. No model decides if 3 pm is fre

## 星数曲线

```mermaid
xychart-beta
    title "Hiberius/whatsapp-receptionist 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 44
    line [36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-03 36 → 2027-01-02 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `025fdc3fc58f` · [字段定义](../../DATASET.md)*
