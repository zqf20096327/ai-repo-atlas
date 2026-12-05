# awahids/monli

⭐ 10 · TypeScript · 推送 2026-11-21 · [GitHub](https://github.com/awahids/monli) · [官网](https://monli.fun) · 个人维护

**面向个人用户的记账与财务目标管理应用**

Qala Saku（前身 Monli）是一个个人财务管理应用，功能包括收支记录与自定义分类、按类别设置预算并在接近上限时提醒、交互式图表与月度汇总、储蓄目标进度跟踪、跨设备加密同步。付费升级通过 Midtrans 处理，支付状态经 webhook 验证后才写入服务器。PWA 形式支持 Web Push 提醒，由 pg_cron 定时触发。PRO 用户提供小票 OCR 生成交易功能，通过 SumoPod AI 接口实现，默认使用 gpt-4o-mini 模型。部署依赖 Supabase 与 Vercel 环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收支记录、分类预算提醒与交互式财务图表
- PWA Web Push 提醒，pg_cron 定时调度发送
- Midtrans 支付集成，webhook 验证后才升级 PRO
- PRO 小票 OCR 功能，默认 gpt-4o-mini 模型

## 适用场景

- 记录日常收支并按分类管理预算
- 设置储蓄目标并跟踪完成进度
- 拍照扫描小票自动生成交易记录
- 多设备间同步并接收预算超支推送提醒

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7: Qala Saku adalah aplikasi pengelola keuangan pribadi yang membantu kamu mencatat pengeluaran, memonitor pemasukan, m
> L63: - `SUMOPOD_MODEL` – ID model SumoPod AI (`gpt-4o-mini` default; supports `gpt-4o`)

## 星数曲线

```mermaid
xychart-beta
    title "awahids/monli 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `a7fb81794fe1` · [字段定义](../../DATASET.md)*
