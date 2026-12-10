# karthikrshet/trailcut

⭐ 3 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/karthikrshet/trailcut) · 个人维护

**帮印度基金投资者从 CAS 报表规划省税的 Regular→Direct 计划转换**

读取印度 CAMS/KFintech CAS 基金对账单 PDF，逐笔(lot)计算 Regular 计划佣金损耗，并按候选日期（转长期、退出费结束、ELSS 锁定期满、4 月免税额重置）比较后生成税优化的转换计划，含 STCG/LTCG、豁免分摊与盈亏平衡基线，可导出 CSV/PDF。AI agent 团队负责解释计划，且只引用计算引擎产出的数字，由校验器拒绝未出现在工具输出中的数值；不代下单、不推荐基金。无对账单时支持快速估算；隐私上 PDF 仅内存处理并做 PII 掩码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐 lot 计划转换日期，比较当前/长期/LCG 豁免/锁定期等候选日期
- AI 解释的所有金额由 Decimal 引擎产出，校验器拒绝引擎外的数字
- PDF 内存内解析、PII 掩码、会话 30 分钟内存存储，不落盘
- pytest + Hypothesis 属性测试（引擎覆盖率 ≥90%）与离线 CI evals

## 适用场景

- 上传我的 CAS 对账单，看 Regular 计划每年损失多少佣金
- 拿到一份逐笔的最省税 Direct 计划转换时间表
- 没有对账单时输入金额和费率快速估算佣金损耗

## 场景标签

`金融量化` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L18: **TrailCut is a calculator and explainer, not investment advice.** It never places
> L43: - **Ask the AI**: an agent team that explains your plan and only quotes numbers the
> L99: Agents plan and explain; engine tools calculate. A validator extracts every ₹ amount,
> L131: Set `ANTHROPIC_API_KEY` for written chat answers; without it chat answers from the

## 星数曲线

```mermaid
xychart-beta
    title "karthikrshet/trailcut 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `61a1fb59c3e9` · [字段定义](../../DATASET.md)*
