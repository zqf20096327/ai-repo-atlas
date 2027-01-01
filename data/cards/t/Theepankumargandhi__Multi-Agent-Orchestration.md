# Theepankumargandhi/Multi-Agent-Orchestration

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Theepankumargandhi/Multi-Agent-Orchestration) · 个人维护

**对每条回答做证据核验并标注页码出处的文档问答助手**

基于 LangGraph 状态机（17 个节点）与 FastAPI/React 构建的研究问答系统：从 PDF/Markdown 文档用混合检索（向量+BM25+RRF）回答，每条事实声明映射到检索证据，无支持或矛盾声明的句子被删除，无证据时选择拒答。提供独立的"Check an answer"核验模式（无 LLM 参与、确定性结果），并经 MCP server 暴露给 Claude Desktop/Claude Code/Cursor。内置审核模型拦截不安全请求、算术走计算器、多用户会话持久化与文档按用户隔离。限制：grounding 检查为确定性启发式而非蕴含模型，扫描版 PDF 需先 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条回答经 grounding verifier 核验：拒绝未检索页面的引用、捕捉数字/否定矛盾
- Check an answer 模式无 LLM 参与，结果免费且可复现
- 混合检索（vector+BM25+RRF），嵌入默认本地运行无需 OpenAI key
- 17 节点 LangGraph 流程，Web 搜索需用户逐次批准，离线评测门禁纳入 CI

## 适用场景

- 让 AI 基于自己的文档回答并核验每句话是否有出处
- 把其他聊天机器人或同事的回答粘贴进来逐句核查
- 部署到 Hugging Face Spaces 作为公开演示问答服务

## 场景标签

`文档问答` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A research assistant that answers from your documents and the web, cites where each claim came
> L9: CiteRight checks the answer before you see it. Every factual claim is matched against the evidence
> L27:  time. The same check is available to Claude Desktop, Claude Code or Cursor through the MCP

## 星数曲线

```mermaid
xychart-beta
    title "Theepankumargandhi/Multi-Agent-Orchestration 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-03 23 → 2027-01-01 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `88f4af0a5407` · [字段定义](../../DATASET.md)*
