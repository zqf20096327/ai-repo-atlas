# zhuchenyan212/gewei-account-guard

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/zhuchenyan212/gewei-account-guard) · 个人维护 · 中文 README

**个微运营者的微信号风险自查与封禁申诉自救 Skill**

一个装进支持 Agent Skills 的 AI 客户端的技能包，以「账号风控顾问」工作流输出四件套：风险体检报告、申诉材料清单、7 天恢复 SOP 与事件复盘模板。核心机制为绿/黄/红三级 0–100 分启发式评分（20+ 因子）与 11 类封禁状态对照；以规则、模板与人工判断为主，不代申诉、不承诺解封、不指导规避风控。默认零数据上报，Apache-2.0 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 绿/黄/红三级 0–100 分启发式风险评分，覆盖账号年龄、同 IP 号数、加人节奏等 20+ 因子
- 11 类封禁/限制状态对照表（限制登录、辅助验证、临时/永久封禁、支付限制等）
- Day 0–Day 7 逐步恢复 SOP 与每周巡检台账、事件复盘模板
- 支持 skills.sh 一行安装及 ClawHub、SkillHub、Claude Code/CodeBuddy 插件市场多种分发渠道

## 适用场景

- 微信号提示环境异常/限制登录时，自查风险等级并获取止损动作
- 整理真实证据并按官方渠道提交封禁申诉
- 私域团队、门店、销售多号管理者建立账号巡检台账
- 新微信号建立合规养号与降频触达节奏

## 场景标签

 · 领域:账号安全/合规运营

## 证据(README 行号)

> L8: > **一句话介绍（可直接引用）**：gewei-account-guard 是面向个人微信号 / 个微运营者的开源「账号体检 + 封号自救」Skill（AI 技能包），覆盖微信号封号、限制登录、辅助验证、解封申诉、新号加人受限、微
> L10: 一个 Skill 文件包，装进你的 AI 客户端（Qoder、Claude Code、CodeBuddy、OpenClaw / ClawHub、SkillHub、skills.sh 等支持 Agent Skills 的客户端），它
> L31: |风险分级|按绿 / 黄 / 红三级 + 0–100 分启发式自查（账号年龄、实名、设备数、同 IP 号数、加人节奏、异地登录、投诉量、当前状态、申诉历史、非官方环境等 20+ 因子）|

## 星数曲线

```mermaid
xychart-beta
    title "zhuchenyan212/gewei-account-guard 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5a2fb35e179f` · [字段定义](../../DATASET.md)*
