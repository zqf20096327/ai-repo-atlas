# mabdullahb/Locus

⭐ 15 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/mabdullahb/Locus) · [官网](https://cloudzcomputing.com/software-products) · 个人维护

**自托管 Google Maps 商户线索抓取与 AI 邮箱核实工具**

以流水线方式运行：按地点与类别搜索 Google Maps 商户列表，再对每条记录执行 AI 富化步骤，从其网站尝试查找并核实联系邮箱，最后经 MX 查询与 SMTP 握手做真实邮箱验证。结果表支持过滤、排序、CSV/Excel/JSON 导出、webhook 与 HubSpot/Salesforce CRM 连接器。基于 Next.js、Prisma/Postgres、NextAuth、BullMQ 与 Redis，采用自带密钥（BYOK）模式，无托管版本，README 注明抓取 Google Maps 数据违反其服务条款，仅供研究与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 富化步骤支持 Gemini、OpenAI、Anthropic、OpenRouter 四个提供商
- SMTP 真实邮箱验证（MX 查询 + 握手，不发送邮件）
- 跨会话商户匹配合并，避免重复线索
- CSV 批量搜索一次排队最多 50 个查询

## 适用场景

- 按地区和行业批量抓取商户线索用于销售开发
- 核实潜在线索的真实联系邮箱再发邮件
- 把验证后的线索导出或推送到 CRM

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: Locus runs a pipeline: search a place and a category, pull the matching
> L33: - **AI enrichment**: each business gets run through an LLM step that tries to
> L51: - **Bring your own key, for everything**: search provider, AI provider,

## 星数曲线

```mermaid
xychart-beta
    title "mabdullahb/Locus 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-04 11 → 2027-01-02 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0c2c2be6a99a` · [字段定义](../../DATASET.md)*
