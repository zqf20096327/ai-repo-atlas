# theYahia/hh-mcp

⭐ 11 · TypeScript · MIT · 推送 2026-09-06 · [GitHub](https://github.com/theYahia/hh-mcp) · [官网](https://www.npmjs.com/package/@theyahia/hh-mcp) · 个人维护

**面向 AI 代理的 hh.ru MCP 服务器：职位、简历、薪资查询**

将 hh.ru（俄罗斯/独联体求职平台）API 封装为 19 个 MCP 工具的 TypeScript 服务器：职位搜索、雇主卡片、薪资统计、地区/行业/地铁等目录查询，以及基于雇主 token 和付费简历数据库的候选人简历搜索。无需 token 即可进行职位搜索；紧凑的、对 LLM 友好的输出带有 raw:true 选项，可返回完整的 hh.ru JSON。内置速率限制（5 req/s），针对 429/5xx 错误具备指数退避重试机制。配置了 Claude Desktop/Code、VS Code/Cursor、Windsurf 以及 HTTP (Streamable HTTP) 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 MCP 工具覆盖职位、简历、雇主、薪资与目录查询
- 无 token 可用：职位搜索无需凭证，简历需雇主 token+付费订阅
- LLM 友好的紧凑输出，raw:true 可取完整 hh.ru JSON
- 内置 5 req/s 限速与 429/5xx 指数退避重试

## 适用场景

- 通过 Claude 等代理用自然语言搜索俄罗斯职位
- HR 用户经代理查询候选人简历与薪资统计
- 为代理工作流接入 hh.ru 职位数据

## 场景标签

 · 领域:求职招聘/API 集成

## 证据(README 行号)

> L1: # MCP-сервер для hh.ru API — 19 инструментов для ИИ-агента: вакансии, резюме, зарплаты
> L3: Если вы искали, как подключить hh.ru к Claude или другому ИИ-агенту, — этот сервер даёт агенту поиск по вакансиям и 
> L38: claude mcp add hh -- npx -y @theyahia/hh-mcp

## 星数曲线

```mermaid
xychart-beta
    title "theYahia/hh-mcp 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-10 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fa92530a4fae` · [字段定义](../../DATASET.md)*
