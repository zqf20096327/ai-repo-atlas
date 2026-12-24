# cjboy007/super-sales-agent

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/cjboy007/super-sales-agent) · 个人维护 · 中文 README

**面向外贸业务员的审批门控 AI 销售助手**

开源（Apache-2.0）的外贸销售自动化平台，覆盖收件箱处理、客户档案、回复起草、报价准备、客户开发和订单跟踪。AI 负责意图识别、草稿生成与建议，所有对客户可见的真实动作（发邮件、发报价、改价格）必须经过人工审批门控执行。默认关闭全部外部副作用，克隆即以本地沙盒运行，自带合成演示数据与 mock LLM，接入真实模型需配置一个 API Key；数据存放在仓库外的 SSA_DATA_ROOT 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人工审批门控：真实外联、CRM 写入、正式单证默认全部关闭
- 邮件意图识别并自动归档到客户活动时间线
- 报价草稿附毛利参考、假设条件与缺失信息清单
- 无支持密钥时自动回退本地 mock LLM

## 适用场景

- 外贸团队用 AI 起草客户回复与报价，人工审批后发送
- 只读扫描收件箱做询盘/订单/异常分类归档
- 对潜在客户做 ICP 适配评分并生成开发信建议
- 本地沙盒环境演示销售自动化流程

## 场景标签

`工作流自动化` `AI 助手` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: **开源的 AI 外贸销售助手（Apache-2.0），采用人工审批门控（human-in-the-loop）架构。**
> L5: SSA 覆盖外贸业务员的核心日常工作：收件箱处理、客户档案维护、回复起草、报价准备、客户开发和订单跟踪。AI 负责起草、分析和建议；**所有对客户可见的真实动作（发邮件、发报价、改价格）都必须经过人工审批才会执行**。
> L235: If `SSA_LLM_PROVIDER` is not set, SSA auto-detects `DEEPSEEK_API_KEY` first, then `OPENAI_API_KEY`, then `OPENROUT

## 星数曲线

```mermaid
xychart-beta
    title "cjboy007/super-sales-agent 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-14 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0365fe09b8dc` · [字段定义](../../DATASET.md)*
