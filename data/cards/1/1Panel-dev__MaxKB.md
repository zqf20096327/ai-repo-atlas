# 1Panel-dev/MaxKB

⭐ 23,754 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/1Panel-dev/MaxKB) · [官网](https://maxkb.cn) · 组织维护 · 中文 README

**构建企业级智能体的开源 RAG 平台，面向客服与知识库场景**

MaxKB（Max Knowledge Brain）是一个构建企业级智能体的开源平台，集成 RAG 管线、工作流编排与 MCP 工具调用。它将企业文档、图片、表格自动解析、分块并向量化为可查询的私有知识资产；通过 Workflow 节点与 Agent 编排将重复业务步骤转化为可执行流程；提供零代码嵌入第三方业务系统的方式；并通过标准化 MCP 接口接入 AI 办公生态。技术栈为 Vue.js 前端、Python/Django 后端、LangChain 框架、PostgreSQL + pgvector 数据库，GPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 26,92 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WEB · 协议:MCP

## 能力要点

- 基于 RAG 的多模态知识库：文档、图片、表格自动解析、分块、向量化
- Workflow 节点与 Agent 编排，支持 MCP 工具调用
- 零代码将智能问答嵌入第三方业务系统
- Docker 一条命令启动，Web 界面默认 8080 端口

## 适用场景

- 搭建企业智能客服系统
- 建设公司内部知识库问答
- 把智能问答嵌入现有业务系统
- 教育与学术研究场景的知识问答

## 场景标签

`RAG` `聊天机器人` `文档问答` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: MaxKB = Max Knowledge Brain, it is an open-source platform for building enterprise-grade agents. MaxKB integrates R
> L20: Centered on Workflow nodes and Agent orchestration, MaxKB converts repetitive manual steps into executable AI workf
> L33: docker run -d --name=maxkb --restart=always -p 8080:8080 -v ~/.maxkb:/opt/maxkb 1panel/maxkb

## 星数曲线

```mermaid
xychart-beta
    title "1Panel-dev/MaxKB 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23165 --> 23807
    line [23218, 23223, 23226, 23229, 23238, 23246, 23252, 23255, 23257, 23260, 23274, 23291, 23300, 23301, 23304, 23305, 23313, 23362, 23413, 23425, 23517, 23641, 23697, 23718, 23731, 23741, 23754]
```

2026-11-27 23,218 → 2026-12-26 23,754（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fafce9e0b8a3` · [字段定义](../../DATASET.md)*
