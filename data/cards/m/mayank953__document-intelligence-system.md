# mayank953/document-intelligence-system

⭐ 32 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mayank953/document-intelligence-system) · 个人维护

**文档问答系统设计教学仓库：五个分支从 naive RAG 构建到 AWS 部署**

围绕一个系统设计题（读取公司文档并回答问题）的配套教学项目：上传合同、发票、保单（含扫描件），系统识别文档类型、抽取字段、校验金额，并支持带来源引用的问答、SQL/agent 路由与人工审批。按 5 个分支递进构建（naive RAG→队列/OCR→八种检索对比→agent 与评测→AWS），每步附案例研究、面试指南与实测数字。依赖 uv、Docker、Tesseract，无 API key 时可离线运行，附 13 个无 Docker 教程文件与 144 个测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 分支递进式系统设计教学，每分支附面试问答与案例研究
- 八种检索策略对比并给出实测准确率与成本数据
- 39 题评测集与 144 个测试，无付费模型即可运行
- 附 13 个单文件教程（learn/ 目录）与三套文档数据包

## 适用场景

- 准备系统设计面试中的文档问答/RAG 题目
- 逐分支学习生产级 RAG、OCR 流水线与 agent 评测
- 在 AWS 上部署并测量一套文档智能系统的成本
- 用学习分支间的 git diff 理解每步架构演进

## 场景标签

`文档问答` `RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L15: # Document Intelligence System
> L21: Companies like Adobe, Teradata, American Express and Google have asked this in interviews (sources), and companies 
> L64: Every guide has the same parts: the question, how it works, try it, **move it to the cloud**, and **in the intervie
> L98: |If you want to|Read|

## 星数曲线

```mermaid
xychart-beta
    title "mayank953/document-intelligence-system 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 25 --> 33
    line [26, 31, 32, 32]
```

2026-12-25 26 → 2027-01-02 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6868eeccc7fb` · [字段定义](../../DATASET.md)*
