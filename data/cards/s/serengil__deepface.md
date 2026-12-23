# serengil/deepface

⭐ 23,821 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/serengil/deepface) · [官网](https://www.youtube.com/watch?v=WnUVYQP4h44&list=PLsS_1RYmYQQFdWqxQggXHynP1rqaYXv_E) · 个人维护

**Python 人脸识别与属性分析库，一行代码完成验证与分析**

面向 Python 开发者的人脸识别与属性分析框架，封装 VGG-Face、FaceNet、ArcFace、Buffalo_L 等多种识别模型，后台处理检测、对齐、归一化、表示与验证流程。提供验证、搜索、属性分析（年龄/性别/表情/种族）、嵌入向量提取、实时视频流和反欺骗检测功能，支持 PostgreSQL/Milvus/Qdrant 等多种数据库后端做规模化检索。可通过 PyPI 安装，附 REST/gRPC API、MCP server、Docker 部署脚本及托管 API 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 7,94 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `deepface` 月下载 74,752
- 平台:— · 协议:MCP

## 能力要点

- 封装 10 种人脸识别模型与 10 种人脸检测器，可切换配置
- 一行代码调用 verify/find/analyze，处理检测、对齐、归一化等流水线
- 支持 postgres、milvus、qdrant、pinecone 等多种数据库后端的人脸注册与检索
- 提供 REST API、gRPC、MCP server、Docker 部署及实时视频流分析

## 适用场景

- 判断两张人脸图片是否为同一人，或从图库中检索身份
- 从图片提取年龄、性别、表情、种族等属性
- 通过摄像头做实时人脸识别与属性分析
- 为外部系统（移动/Web 应用）提供人脸识别 REST/gRPC 服务

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: DeepFace is a lightweight face recognition and facial attribute analysis (age, gender, emotion and race) framework 
> L13: A modern face recognition pipeline consists of 5 common stages: detect, align, normalize, represent and verify. Whi

## 星数曲线

```mermaid
xychart-beta
    title "serengil/deepface 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23710 --> 23831
    line [23720, 23729, 23736, 23740, 23741, 23744, 23748, 23758, 23764, 23768, 23771, 23773, 23780, 23784, 23789, 23791, 23796, 23799, 23802, 23815, 23821, 23817, 23819, 23820, 23821]
```

2026-11-24 23,720 → 2026-12-23 23,821（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `679fdc2d7e74` · [字段定义](../../DATASET.md)*
