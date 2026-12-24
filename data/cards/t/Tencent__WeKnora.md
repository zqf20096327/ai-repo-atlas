# Tencent/WeKnora

⭐ 39,988 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tencent/WeKnora) · [官网](https://weknora.weixin.qq.com) · 组织维护 · 中文 README

**企业文档知识平台：RAG 问答、agent 任务与 Wiki 三合一**

腾讯开源的 LLM 知识框架，面向企业文档理解、语义检索与推理，RAG、agent、Wiki 三种模式共享同一知识库。机制上包含混合检索与多模态解析并附引用、多步推理 agent（技能沙箱、MCP、本地浏览器控制）、知识图谱 Wiki 与回滚；数据源自动同步飞书/Confluence/Notion 等十余种，支持 PDF/Word 等 10+ 格式；31 个内置模型供应商可切换，向量库与存储后端可替换。部署提供 Docker Compose、Helm、Lite 单二进制与桌面应用（需自行从源码构建）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 38,254 位贡献者
- 涨星:近 1 天 **+175**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- RAG / Agent / Wiki 三模式共享同一知识库
- 31 个内置模型供应商目录，LLM、向量库、存储后端均可替换
- agent 技能在 Docker/E2B/Cube 沙箱运行，支持 MCP 与本地浏览器接管
- 多工作区 RBAC 与 Langfuse 追踪

## 适用场景

- 把团队文档导入后做带引用的可核查问答
- 让 agent 执行多步知识任务并操作浏览器
- 自动同步飞书/Confluence 等知识源并维护 Wiki
- 私有化部署并保留数据在自有环境

## 场景标签

`RAG` `文档问答` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L32: WeKnora is an open-source, LLM-powered knowledge framework for enterprise document understanding, semantic retrieva
> L38: Use RAG to look things up, the agent for multi-step tasks, and the wiki to organize knowledge. All three work on th
> L49: - **Models**: 31 built-in vendors with a generated model catalog, including OpenAI, DeepSeek, Qwen (Alibaba Cloud),

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/WeKnora 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 37905 --> 40091
    line [38087, 38216, 38291, 38370, 38417, 38445, 38526, 38665, 38769, 38860, 38917, 38968, 39076, 39225, 39313, 39381, 39405, 39444, 39515, 39545, 39638, 39686, 39708, 39724, 39790, 39843, 39909]
```

2026-11-25 38,087 → 2026-12-24 39,909（+1,822）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1b675ada5471` · [字段定义](../../DATASET.md)*
