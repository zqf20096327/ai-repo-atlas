# zhouwu97/SYLUlive

⭐ 24 · Dart · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/zhouwu97/SYLUlive) · [官网](https://sylulive.online/) · 个人维护 · 中文 README

**沈理工学生的非官方校园服务 App，集成课表成绩与 AI 问答**

由沈阳理工大学学生开发维护的非官方校园 App，聚合课表、成绩、GPA、考试、培养方案、食堂评价、社区、竞赛组队与校园工具，目前主要提供 Android 正式版本。技术栈为 Flutter 客户端、Go/Gin 服务端、PostgreSQL/pgvector，校园 AI 部分用 Python/LangChain/RAG 构建公共知识问答，另提供独立 MCP 服务。个人教务访问正转向设备侧本地完成，声明密码与 Cookie 不进入日志、AI、MCP 或备份。源码采用 MITNC-1.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 课表/成绩/考试/培养方案/学分等学业功能一站式集成
- 校园公共知识 RAG 问答服务（Python/LangChain/pgvector）
- 提供独立 SYLUlive MCP 服务与部署文档
- 个人教务数据转向客户端本地获取与存储

## 适用场景

- 查询课表、成绩、考试安排与学业进度
- 查看食堂评价与参与校园社区互动
- 通过 AI 助手查询校园政策与公共信息
- 竞赛信息浏览与组队招募

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L35: 沈理校园（SYLUlive）是一款由沈阳理工大学学生自主开发和维护的非官方校园 App，面向沈阳理工大学（Shenyang Ligong University）学生，提供课程表、成绩查询、GPA、考试安排、培养方案与学分、食堂评价
> L111: |校园 AI|Python / LangChain / RAG|
> L128: python-rag-service/   校园公共知识 RAG

## 星数曲线

```mermaid
xychart-beta
    title "zhouwu97/SYLUlive 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 24
    line [20, 22, 23, 23]
```

2026-12-27 20 → 2027-01-02 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4f96cfddca76` · [字段定义](../../DATASET.md)*
