# vibhinnaashrivastava/AI-powered-alumni-management-mentorship-platform-Alumni-Connect-

⭐ 4 · JavaScript · 推送 2026-12-27 · [GitHub](https://github.com/vibhinnaashrivastava/AI-powered-alumni-management-mentorship-platform-Alumni-Connect-) · 个人维护

**学生与校友的连接、导师匹配与就业信息全栈平台**

AlumniConnect 是连接学生、校友、教师和管理员的全栈平台：校友目录搜索与验证审核、导师推荐（规则 40% + 本地 MiniLM 语义 60% 的混合评分）、导师请求流转、活动/职位发布与审核、审计日志与成功故事。AI 部分包括导师推荐语义评分、35 块职业文档的本地 RAG 问答（默认离线 local-rag，可选 Gemini key 切换 llm-rag）、带 SHA-256 键的嵌入缓存表。FastAPI 不可用时自动退化为纯规则匹配。提供 Docker 四容器编排与 Windows 非 Docker 启动脚本，README 未涵盖云部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合导师推荐：60% 本地 MiniLM 语义分 + 40% 规则分，FastAPI 关闭时退回纯规则
- 职业指南 RAG 默认完全离线（local-rag），可选 Gemini 切换 llm-rag，含 email/phone 脱敏与 off-topic/医疗 guardrails
- 嵌入缓存：384 维向量以 SHA-256(model+text) 存入 ai_embedding_cache 表，验证/编辑时自动失效
- 4 角色（STUDENT/ALUMNI/FACULTY/ADMIN）权限体系与 admin 审核、审计日志

## 适用场景

- 高校管理校友名录、验证与活动/职位发布审核
- 学生按技能与职业目标获得导师推荐并发起导师申请
- 在无外网 API key 的环境本地运行职业指导问答

## 场景标签

`RAG` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: College alumni aur students ko ek hi jagah connect karne wala portal. Students verified alumni se mentor dhoondh sak
> L13: - **Mentor recommendations aur mentorship:** pehle rules (skills, career goal, industry, department) se suggestions
> L14: - **Career guide:** 8 curated career docs (resume, SDE prep, internships, roadmaps, mentorship etiquette) ko 35 chu

## 星数曲线

```mermaid
xychart-beta
    title "vibhinnaashrivastava/AI-powered-alumni-management-mentorship-platform-Alumni-Connect- 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-30 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6dffbd8a90d2` · [字段定义](../../DATASET.md)*
