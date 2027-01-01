# sarasinha1207/SIH26239

⭐ 75 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sarasinha1207/SIH26239) · [官网](https://aarohan-ai-platform.vercel.app/) · 个人维护

**为部落事务部打造的奖学金 AI 预审与核验平台**

面向印度部落事务部（MoTA）的奖学金/研究基金管理平台，覆盖 ST 学生申请、审核官核验与部级行政管理三类角色。核心机制包括：提交前扫描质量检测（模糊度、对比度、倾斜）、跨文档姓名一致性比对、0-100% 可解释就绪评分、确定性规则引擎判定资格（LLM 仅用于通俗解释），以及分屏核验控制台、DBT 打款校验、双语无障碍界面。为参赛项目（SIH Problem 26239），README 未提供部署实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提交前扫描质量预检：模糊/对比度/亮度/倾斜分析
- 跨文档姓名一致性校验并标记差异而非直接拒件
- 0-100% 可解释就绪评分与自动三级审核队列分流
- 分屏核验台展示原始证书与 OCR 边界框提取

## 适用场景

- 学生提交奖学金申请前检查材料质量与资格
- 审核官在分屏界面比对表单与证书、一键发补件通知
- 部委管理者监控预算拨付与地区覆盖指标

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L2: Aarohan is an AI-enabled scholarship management platform built for the Ministry of Tribal Affairs. It prevents avoid
> L24: - **Rules Over Black-Box Models**: Deterministic rules engines decide eligibility and scheme compliance; AI/LLM com
> L81: - **AI-Assisted Document Intelligence & Scan Quality Pre-Checks**:

## 星数曲线

```mermaid
xychart-beta
    title "sarasinha1207/SIH26239 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 39 --> 81
    line [42, 50, 54, 63, 65, 72, 75, 76, 77, 78, 77, 76, 75, 76, 75, 75]
```

2026-12-05 42 → 2027-01-01 75（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f5df2524b10c` · [字段定义](../../DATASET.md)*
