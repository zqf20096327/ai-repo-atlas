# pingfanfan/coding-plan-index

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-09-17 · [GitHub](https://github.com/pingfanfan/coding-plan-index) · [官网](https://cp.pingfan.me) · 个人维护 · 中文 README

**AI 编程套餐与 API 价格的官方来源数据库，含比较视图**

基于厂商官网采集的 AI 编程订阅、团队套餐、额度窗口与 API 价格数据库，收录 20 个产品家族并含独立 AI 视频品类。数据以 data/*.yml 存储，经 Zod 校验；支持最多四项并排比较及按价格、Agent 能力与可用量的决策视图。每条记录附官方来源与核验日期；GitHub Actions 定时检查官方页面变化并创建审核 Issue，人工核验后才更新，未披露数字不发布。网站代码采用 Apache 2.0 许可。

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

- 收录 20 个产品家族的价格/额度数据，标注官方来源与核验日期
- 每 4 小时检查官方页面与 X 账号，变化仅创建审核 Issue 不自动改写
- 最多四项并排比较与价格/Agent 能力/可用量决策视图
- 静态构建部署于 Cloudflare Pages，数据 YAML 经 Zod 校验

## 适用场景

- 比较各家 AI 编程订阅套餐的价格与额度
- 查询某厂商 API 定价并核对其官网出处
- 跟踪赠送 Token、限时折扣等活动与到期情况

## 场景标签

 · 领域:数据聚合/价格信息

## 证据(README 行号)

> L11: 基于厂商官网的 AI 编程套餐、额度窗口与 API 价格数据库。当前收录 20 个主流产品家族，并包含独立 AI 视频品类。
> L85: - 缺少官方来源的价格或额度不发布。

## 星数曲线

```mermaid
xychart-beta
    title "pingfanfan/coding-plan-index 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3344c056d33c` · [字段定义](../../DATASET.md)*
