# jimmytherat33/linkedin-hunter

⭐ 9 · JavaScript · 推送 2026-11-30 · [GitHub](https://github.com/jimmytherat33/linkedin-hunter) · 个人维护

**求职者的 LinkedIn 一键批量投递与骗局识别扩展**

以浏览器扩展形式（Firefox/Chrome/Tampermonkey）运行的 LinkedIn 求职自动化工具：抓取 1-10 页职位列表，按骗局风险 0-100 评分（未认证职位扣 90 分），支持按标题/关键词/分数/Easy Apply/认证徽章过滤，随后自动开标签页填表、上传简历、回答问题并提交，记录已投递职位避免重复，可导出 CSV。安全机制包括每次投递前确认、每日上限（默认 25、最大 150）与随机延迟，仅使用用户已登录会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 职位抓取、骗局风险评分（0-100）、过滤与批量 Easy Apply 全流程
- 识别预付费用、索要 SSN/银行账户、紧急话术等多类骗局特征
- 已投递记录防止重复申请，支持 CSV 导出
- 每次投递前确认、每日上限（默认 25）与随机延迟

## 适用场景

- 批量投递 LinkedIn Easy Apply 职位省去重复填表
- 投递前自动筛掉疑似骗局职位
- 导出投递记录留档跟踪

## 场景标签

 · 领域:求职/浏览器自动化

## 证据(README 行号)

> L35: 🛡️ **Score** — Rates every job 0-100 for scam risk. Red = danger, green = safe. Unverified jobs get -90 penalty ins
> L39: ⚡ **Batch Apply** — Opens tabs, fills forms, uploads CV, answers questions, submits, auto-closes. All by itself.

## 星数曲线

```mermaid
xychart-beta
    title "jimmytherat33/linkedin-hunter 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-10 9 → 2026-12-11 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6cd39eab5355` · [字段定义](../../DATASET.md)*
