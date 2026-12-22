# medevs/smart-portfolio

⭐ 46 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/medevs/smart-portfolio) · [官网](https://medevsmaker.vercel.app) · 个人维护

**可漫游 3D 农场作品集网站，附带可选知识库问答 API**

基于 Next.js/React Three Fiber 的个人作品集网站，主体是一个可漫游的中阿特拉斯农场 3D 场景，含物品目录、日志博客、赞助目录等页面，这些页面无需 API key 即可运行。AI 部分为可选知识服务：/api/chat 提供有边界的纯文本问答端点，依赖 OPENAI_API_KEY 与 Supabase 知识库，需单独运行 npm run generate 建立索引，会产生 provider 费用且非事务性。部署目标为 Vercel，CI 在 Node 22 上运行检查与构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Three.js/Rapier 实现的可漫游 3D 农场与游戏规则（进度、背包、存档校验）
- /api/chat 有界纯文本问答端点，含请求字节限制、超时、取消与背压处理
- Supabase 知识库索引流程：旧 ID 快照、新块写入验证后再清理
- Markdown 博客系统：frontmatter、slug 校验、分类链接、标题 ID 生成

## 适用场景

- 作为个人作品集展示项目与博客
- 在作品集站点上提供关于站主的问答聊天服务
- 以游戏化方式引导访客浏览项目内容

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: The farm, catalog, journal, blog and reference pages work without API keys.
> L87: `/api/chat` remains a bounded plain-text API. It is independent of the farm's
> L94: |`OPENAI_API_KEY`|Model and embedding provider access|

## 星数曲线

```mermaid
xychart-beta
    title "medevs/smart-portfolio 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 45 --> 48
    line [46, 47, 46, 46]
```

2026-11-23 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0074096f72e5` · [字段定义](../../DATASET.md)*
