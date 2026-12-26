# emelia-io/claude-outreach

⭐ 26 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/emelia-io/claude-outreach) · [官网](https://emelia.io) · 组织维护

**面向 B2B 销售团队的 Claude Code 外联技能包，覆盖获客到回复全流程**

以 Claude Code Skill/插件形式分发的 B2B 外联流程包：包含 17 个子技能与 5 个子代理，按 ICP 定义、名单构建、邮箱/电话查找、验证、个性化文案、序列设计、送达率检查、活动创建、回复分拣等步骤组织为斜杠命令。数据与发送通过 Emelia 的 MCP 服务器或 REST API 完成，需 Emelia 账户；无账户时以 dry run 模式仅生成文件不发送。技能文件保留在本机，MIT 许可，附带基准对比与送达率门控机制。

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

- 17 个子技能、5 个子代理，以 /outreach 斜杠命令组织全流程
- 通过 Emelia MCP 服务器或 API key 接入数据富化与发送
- 送达率作为门控：warmup、SPF/DKIM/DMARC 未就绪时阻止发送
- 无账户时 dry run：仅产出名单与文案文件，不发送不计费

## 适用场景

- 一个下午为新市场发起第一封冷邮件活动
- 清洗并验证已购的 4,000 行旧名单后再花费富化额度
- 审计邮件进垃圾箱的原因并获取加量计划
- 为多个客户账户复用同一套外联 playbook

## 场景标签

 · 领域:销售/营销自动化

## 证据(README 行号)

> L3: **Run your whole outbound from Claude Code.** Define who you are targeting, build the
> L29: and it is what this repository packages. Each skill holds the procedure, the field
> L40: You do not need to be technical. You need Claude Code and, for anything that

## 星数曲线

```mermaid
xychart-beta
    title "emelia-io/claude-outreach 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-24", "2026-12-26"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-27 24 → 2026-12-26 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fb9327592834` · [字段定义](../../DATASET.md)*
