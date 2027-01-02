# Md-Emon-Hasan/MediGenius

⭐ 54 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Md-Emon-Hasan/MediGenius) · [官网](https://medigenius.onrender.com) · 个人维护

**带确定性安全层的多智能体健康问答助手**

基于 LangGraph StateGraph 与 Groq 模型的多智能体医疗问答管线：九个智能体分工，在每次 LLM 调用前后运行确定性安全检查——危机检测正则门、儿科/妊娠剂量与药物相互作用硬拒绝、剂量数字仅保留检索来源可佐证者、生成后诊断核验与复核队列。检索并行扇出 RAG（ChromaDB）、Wikipedia 与 Tavily，支持英文/孟加拉语/Banglish 危机语句识别，附离线评测套件（10 族、447 次调用、一条命令可复现），后端 FastAPI、前端 React，提供在线 demo。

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

- 模型调用前后的确定性安全层：危机门、拒答主题、剂量接地、诊断核验共六阶段，其中五阶段不涉及模型
- 危机语言在约 0.01s 内返回固定求助热线响应，不消耗 LLM 调用
- 并行检索：RAG、Wikipedia、Tavily 同时扇出，带每分支超时
- 离线评测套件以一条命令复现，含 10 族组件级指标与基准对比

## 适用场景

- 为健康类产品接入带安全检查的医疗问答管线
- 对症状描述做结构化整理供临床医生预诊阅读
- 识别危机语言并返回求助热线而非继续对话
- 参考其确定性安全门与检索评测协议设计类似系统

## 场景标签

`多智能体` `聊天机器人` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28: MediGenius treats refusing as a feature rather than a failure. It answers everyday health questions in plain
> L35: A multi-agent pipeline built as a LangGraph `StateGraph` over Groq models. Nine agents split the work so that
> L45: |`PlannerAgent` → `ParallelRetrievalAgent`|Fans RAG, Wikipedia and Tavily out concurrently with per-branch timeouts

## 星数曲线

```mermaid
xychart-beta
    title "Md-Emon-Hasan/MediGenius 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-12-03 54 → 2027-01-02 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1711dbefaf29` · [字段定义](../../DATASET.md)*
