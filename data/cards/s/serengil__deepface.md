# serengil/deepface

⭐ 23,789 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/serengil/deepface) · [官网](https://www.youtube.com/watch?v=WnUVYQP4h44&list=PLsS_1RYmYQQFdWqxQggXHynP1rqaYXv_E) · 个人维护

**Python 人脸识别与人脸属性分析库：一行代码完成验证/分析**

轻量级人脸识别与人脸属性分析（年龄、性别、表情、种族）框架，封装 VGG-Face、FaceNet、ArcFace、Buffalo_L 等 10 个模型，将检测、对齐、表示、验证流程封装为单行调用。支持数据库化识别（postgres/milvus/qdrant 等后端）、实时摄像头流、反欺诈检测，并可通过 REST/gRPC API 或 MCP Server 对外提供服务，另附托管版 deepface.dev。PyPI 安装默认运行于 ONNX Runtime，可切换 TensorFlow/PyTorch。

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

- 封装 10 个人脸识别模型与 9 种检测器，单行调用 verify/find/analyze
- 数据库化识别：register/search/identify 支持 pgvector、milvus、pinecone 等 15 种后端
- 提供 REST、gRPC、MCP Server 三种服务形态及 Docker 部署脚本
- 包含反欺诈模块与实时摄像头流分析

## 适用场景

- 对两张人脸图做同一人验证
- 在图库中检索输入人脸的身份
- 从图像提取年龄、性别、表情、种族属性
- 通过 API 把人脸识别接入移动或 Web 应用

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: DeepFace is a lightweight face recognition and facial attribute analysis (age, gender, emotion and race) framework 
> L13: A modern face recognition pipeline consists of 5 common stages: detect, align, normalize, represent and verify. Whi

## 星数曲线

```mermaid
xychart-beta
    title "serengil/deepface 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 23686 --> 23798
    line [23695, 23700, 23701, 23704, 23709, 23712, 23713, 23716, 23718, 23720, 23729, 23736, 23740, 23741, 23744, 23748, 23758, 23764, 23768, 23771, 23773, 23780, 23784, 23789]
```

2026-11-13 23,695 → 2026-12-12 23,789（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `05124167c502` · [字段定义](../../DATASET.md)*
