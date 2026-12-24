# ZealHaven/Zeal-JobHunt

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ZealHaven/Zeal-JobHunt) · 组织维护

**自托管求职助手：抓取职位、匹配简历并生成定制 CV 与求职信**

以 Node.js + PostgreSQL 构建的自托管应用：从多个公开职位板抓取职位并按 apply URL 去重，入库前基于用户主 CV 与地理位置做评分过滤，按价值公式排序，并提供状态跟踪、收藏与备注。针对单个职位可一键生成定制 CV（经无头 Chrome 导出 PDF）与 250–350 词求职信，AI 提供商由各账户自行配置并加密存储密钥。支持 OIDC 多租户部署，也可本地单用户运行，数据全部存于用户自己的数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抓取 12+ 公开职位源，抓取时按 CV 与条件过滤
- 按账户配置 OpenAI/Anthropic 兼容提供商，密钥加密存储
- 一键生成职位定制 CV（PDF）与求职信
- OIDC 多租户隔离与隐私导出/擦除

## 适用场景

- 聚合多个职位板的职位并按自身背景排序过滤
- 针对具体职位生成定制化 CV 和求职信
- 跟踪求职流程状态（新投→面试→offer）
- 自托管场景下管理个人求职数据

## 场景标签

`AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: Self-hosted job-hunting assistant. It fetches vacancies from public job boards, scores them against your own master 
> L17: - **Per-account AI providers** — OpenAI- or Anthropic-compatible API keys or an `opencode auth export` bundle, stor

## 星数曲线

```mermaid
xychart-beta
    title "ZealHaven/Zeal-JobHunt 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ecc16b25705d` · [字段定义](../../DATASET.md)*
