# xiongQvQ/-b2b-lead-hunter-skill

⭐ 43 · Python · 推送 2026-11-05 · [GitHub](https://github.com/xiongQvQ/-b2b-lead-hunter-skill) · [官网](https://b2binsights.io/) · 个人维护 · 中文 README

**给外贸业务方做客户挖掘与开发信发送的 AI 技能包**

一套供 Claude Code、Codex 等可执行本地 Python 的宿主调用的 Skill 资源目录：操作协议 + Python 运行器 + SQLite 状态 + Serper/Jina/Treg/Jev 适配器。流程覆盖企业调研、决策人发现、海关信号核查、开发信草稿与批准后的首次发送，内置微美元级费用预留与账户预算上限、人工企业审核与逐封邮件批准门禁、域名级防重复触达。支持 fixture 模式离线闭环演示；未配置 SMTP 不阻断联系人与草稿环节。当前版本要求 Python 3.11+，原生 Windows 未适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Serper/Jina/Treg/Jev 四类适配器与统一 leadctl.py CLI 入口
- 微美元级费用预留、单请求上界授权与账户预算约束
- 人工企业审核与逐封邮件批准后方可发送的门禁流程
- fixture 模式离线闭环演示（合成数据、无真实调用与发信）

## 适用场景

- 按 ICP 与采购证据层级筛选海外潜在买家并挖掘决策人
- 生成开发信草稿并经人工批准后做首次触达
- 核对每次调用的费用预留与账户预算
- 在无凭据环境下用合成数据演练完整流程

## 场景标签

 · 领域:外贸/B2B销售获客

## 证据(README 行号)

> L3: 可供 Claude Code、Codex 等可执行本地 Python 的宿主调用的完整资源目录：Skill 操作协议 + Python 运行器 + SQLite 状态 + Jev/Treg/Serper/Jina 适配器 + 批量宿
> L107: waiting_host 是默认协作状态。Claude Code/Codex 按 Skill 批量读 inputs、生成符合契约的结果并提交，无需你逐条手工改 JSON。
> L144: **先找购买理由，再找近期采购窗口，最后找联系人和渠道。** 邮箱只是执行资源，不是需求证据。详见 references/acquisition-business.md。

## 星数曲线

```mermaid
xychart-beta
    title "xiongQvQ/-b2b-lead-hunter-skill 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-25", "2026-12-02"]
    y-axis "stars" 36 --> 44
    line [38, 37, 41, 42, 43, 43]
```

2026-10-30 38 → 2026-12-02 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0080b9607051` · [字段定义](../../DATASET.md)*
