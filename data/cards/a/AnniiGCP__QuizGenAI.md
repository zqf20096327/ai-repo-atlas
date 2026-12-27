# AnniiGCP/QuizGenAI

⭐ 18 · JavaScript · 推送 2026-12-23 · [GitHub](https://github.com/AnniiGCP/QuizGenAI) · 组织维护

**AI 动态测验生成与评估平台，面向教育考核场景**

由黑客松团队构建的测验平台：从主题关键词或上传文档生成多题测验，LLM 输出经 Pydantic 契约严格校验以保证题目 JSON 结构可复现。前后端分离（React + FastAPI），含 Argon2 认证、限时答题界面、服务端自动评分、历史成绩与全球排行榜，数据库支持 PostgreSQL 或默认 SQLite，提供 Swagger/OpenAPI 文档。安装需 Python 3.10+ 与 Node.js 18+，前后端分别启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从主题关键词或文档文本生成可定制难度的多题测验
- Pydantic 契约严格校验 LLM 输出结构（题目/选项/答案/解析）
- Argon2 密码哈希、会话管理与用户档案持久化
- 答题计时、即时判分、历史成绩与排行榜

## 适用场景

- 从上传的文档材料自动生成测验题
- 组织限时答题并自动评分记录成绩
- 查看学习者历史表现与全球排行榜

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L21: **QuizGenAI** was built during a competitive Hackathon where it secured **🥈 2nd Prize**. The project addresses the 
> L37: - **Contract-First JSON Schema Output:** LLM responses are strictly validated through Pydantic contracts to guarant
> L60: - **AI & LLM Services:** Structured Output Generation, NVIDIA NIM / Groq / OpenAI LLM APIs

## 星数曲线

```mermaid
xychart-beta
    title "AnniiGCP/QuizGenAI 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-10", "2026-12-27"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-28 16 → 2026-12-27 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `310f8c3052bb` · [字段定义](../../DATASET.md)*
