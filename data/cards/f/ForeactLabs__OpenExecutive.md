# ForeactLabs/OpenExecutive

⭐ 5,860 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ForeactLabs/OpenExecutive) · [官网](https://openexecutive.ai) · 组织维护

**给企业领导层的虚拟高管团队：单一高管人设背后由 8-9 个专员 agent 支撑**

由 ForeAct Labs 开发的虚拟高管系统（FastAPI 后端 + Next.js Web UI）：对外呈现单一一致的高管声音，内部由战略、财务、法务、运营等九个专员 agent 加一个分诊 agent 组成。支持审批级别与支出审批范围、跨会话情景记忆（SQLite）、ChromaDB 双层 RAG（内置管理知识 + 企业文档）、内置定时任务调度、Chrome 扩展浏览器操作，以及 Slack/Discord/Telegram/邮件/Google Workspace/Microsoft 365/Notion/Confluence/MCP 等集成。要求 Python 3.11+ 和 Node 22.6+，API 须单实例运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一高管人设输出，内部多 agent 架构对用户隐藏
- As you / As me 模式代写邮件或代执行任务，配 Approvals 审批控制
- 双层 RAG：内置管理知识 + 企业文档，存于本地 ChromaDB
- 支持 Claude、OpenRouter 模型及 Ollama/LM Studio/vLLM 本地模型，可按 agent 混配

## 适用场景

- 让 AI 高管团队处理战略、财务、法务等领域的问答与跟进
- 授权 AI 以我的口吻回复 Gmail/Outlook 收件箱
- 同步 Notion/Confluence/网盘内容到知识库供团队问答
- 通过 Chrome 扩展让 AI 在网页上代为完成操作

## 场景标签

`多智能体` `RAG` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L8: Open Executive is designed to transform leadership and management. Highly configurable, it can be deployed at any ma
> L22: Developed by ForeAct Labs, Open Executive provides a single coherent executive voice backed by nine specialist AI a
> L72: **Bring your own model.** Open Executive runs on Claude, on any model OpenRouter offers (GPT, Gemini, Llama, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "ForeactLabs/OpenExecutive 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5801 --> 5865
    line [5806, 5812, 5814, 5819, 5824, 5829, 5834, 5837, 5836, 5833, 5834, 5841, 5844, 5847, 5849, 5853, 5856, 5860]
```

2026-11-13 5,806 → 2026-12-04 5,860（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ea104cd0815c` · [字段定义](../../DATASET.md)*
