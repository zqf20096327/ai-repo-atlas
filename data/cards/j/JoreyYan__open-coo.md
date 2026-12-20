# JoreyYan/open-coo

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/JoreyYan/open-coo) · [官网](https://open-coo-demo.vercel.app) · 组织维护 · 中文 README

**让 AI COO 接管公司日常运营并自我升级的开源系统**

由一家 YC China '23 制造业公司开源的 AI COO 系统：AI 以“大飞”身份驻在飞书群、会议与 ERP 侧边栏，执行逐小时事项审查、预订会议、转写纪要、生成 DFMEA、盯产线告警，并在沙箱中修改自身代码与 ERP，带 5 分钟公示期、健康检查与自动回滚的护栏机制（不可触碰鉴权、密钥与升级发布代码）。事实数据来自 ERP，写入需人工确认。本地演示无需数据库、飞书或 LLM key，Node 18+ 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自我升级流水线：沙箱改码、PR 公示 5 分钟、健康检查失败 7-8 分钟内自动回滚
- 接入飞书消息、会议、文档与 ERP 等多源公司上下文
- 护栏机制：禁改鉴权/密钥/升级代码，禁 DROP/TRUNCATE 等写操作
- 事实来自 ERP、写入走 prepare→execute→receipt 且需人工确认

## 适用场景

- 制造业公司让 AI 代理跟进采购单、质量问题的日常流转
- 在飞书群聊中通过 AI 召集会议、转写纪要并生成任务
- 让 AI 监测产线测试数据并在发现 ERP 盲区时自动修复
- 本地用模拟数据体验 AI COO 的完整工作流

## 场景标签

`工作流自动化` `语音识别` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Feishu (Lark) + an AI COO + an ERP. Together they give the AI more than 90% of the company's context,
> L24: It changes its own code, ships the change, and takes it back if it breaks. Nobody has to lift a finger.
> L39: What makes this safe is the fence: it cannot touch sign-in and permissions, secrets, or its own upgrade and release

## 星数曲线

```mermaid
xychart-beta
    title "JoreyYan/open-coo 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `2a5de45a0e5a` · [字段定义](../../DATASET.md)*
