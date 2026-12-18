# samirlindskog538-web/muse-wechat-ilink-skill

⭐ 42 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/samirlindskog538-web/muse-wechat-ilink-skill) · 个人维护 · 中文 README

**让 Muse agent 自主部署微信 iLink 接入的 skill**

一份面向 Muse agent 的部署说明包（SKILL.md 加模板与脚本），指导 agent 克隆上游开源桥仓库、按步骤完成扫码登录、Owner 绑定、5 秒轮询 hook、主动推送与看门狗部署。仓库不含桥本身代码，另附真实部署中沉淀的故障排查手册，如 context_token 约 4.5 小时过期等处理办法。需要一台常驻运行的机器（如 Muse 云端环境），登录会话过期后需重扫码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 部署说明书+检查清单+故障排查手册三件套
- hook 每 5 秒长轮询，mv 原子认领防重复回复
- 看门狗每 5 分钟检查心跳，token 过期告警去重
- owner.json 白名单控制唤醒权限

## 适用场景

- 让我的 Muse agent 自己完成微信接入部署
- 微信上和 Muse 实时收发消息并接收主动推送
- 排查微信桥推送失败、token 过期等线上故障

## 场景标签

 · 领域:即时通讯接入/agent 技能

## 证据(README 行号)

> L19: - 一份给 Muse agent 看的部署说明书：`SKILL.md`
> L29: 这个 skill 教 Muse 去克隆上游仓库、按上游 `AGENTS.md` 部署，并补上 2026-11-26 至 2026-11-28 一次真实部署里验证过的生产经验。
> L37: Muse 会按 `SKILL.md` 自己完成部署，你只需要在扫码那一步拿出微信扫一下，之后在 10 分钟内给机器人发第一条消息完成主人绑定。

## 星数曲线

```mermaid
xychart-beta
    title "samirlindskog538-web/muse-wechat-ilink-skill 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 40
    line [3, 4, 7, 9, 10, 16, 21, 22, 24, 29, 30, 33, 35, 37]
```

2026-11-30 3 → 2026-12-18 37（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dd1bbbf650bc` · [字段定义](../../DATASET.md)*
