# idan-rubin/hayiti

⭐ 3 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/idan-rubin/hayiti) · 个人维护

**从照片、票据与日历重建旅行行程的个人日志应用**

hayiti 是一个行程重建与个人日志工具：用户授权 ChatGPT 通过其 skill 和 MCP 工具读取照片、乘车收据、刷卡记录、日历事件与保存地点，逐日推断停sites顺序并生成地图；每个停sites需用户确认后保存。不直连银行或邮箱。提供网页应用、可离线的便携单文件日志、无账号导入（.csv/.ics/.eml）与手动录入三条路径；分享链接为只读且不含照片。地图使用 OpenFreeMap/OpenStreetMap 等数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ChatGPT skill 与 MCP 工具从多源证据重建每日行程
- 每个停sites先预览、经用户批准才保存，不猜测连锁门店分支
- 便携单文件日志可离线使用，支持备份导出与只读分享
- 支持 .csv 交易、.ics 日历、.eml 邮件文件导入及手动录入

## 适用场景

- 旅行结束后从照片和消费记录还原每天去了哪里
- 朋友问起餐厅名时查找当时的行程记录
- 无账号状态下导入文件离线整理行程

## 场景标签

`文档解析` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: With hayiti, ChatGPT rebuilds your trip one day at a time from the photos, ride receipts, card purchases, calendar e
> L17: You choose which sources ChatGPT can use. With hayiti’s skill, ChatGPT pieces together where you went and in what o
> L19: hayiti never connects directly to your bank, mailbox or photo library. Its playbook is written in Markdown, and the

## 星数曲线

```mermaid
xychart-beta
    title "idan-rubin/hayiti 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `69a3560f59a7` · [字段定义](../../DATASET.md)*
