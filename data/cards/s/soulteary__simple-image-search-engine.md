# soulteary/simple-image-search-engine

⭐ 157 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/soulteary/simple-image-search-engine) · [官网](https://soulteary.com/2023/11/15/use-redis-to-build-a-lightweight-vector-database-application-image-search-engine-part-1.html) · 个人维护 · 中文 README

**教程：用 Redis 向量数据库三步搭建以图搜图/文搜图引擎**

以教程形式组织的图片搜索引擎构建指南：用 FFmpeg 准备图片数据集，将图片处理为向量并用 Redis 构建轻量向量索引，实现向量搜索、以图搜图与文本搜索图片。附带离线 CPU 验证流程（CPU 版 torch/torchvision + requirements 安装 + smoke.py），使用小型 CLIP 模型与 mock 客户端验证 Redis 索引配置，不下载预训练权重；GPU 方案使用 CUDA 运行时并需检查驱动兼容性，源码发布不提供容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三步教程：FFmpeg 备数据 → Redis 建向量索引 → 实现向量搜索
- 支持以图搜图与文本搜索图片两种检索方式
- 提供离线 CPU 验证流程（小型 CLIP 模型 + mock Redis 客户端）
- 附 GPU 方案（CUDA 运行时），需自行检查驱动兼容性

## 适用场景

- 学习用 Redis 搭建向量数据库图片检索应用
- 为自己的图片集搭建以图搜图服务
- 练习 CLIP 向量化与文本搜图流程

## 场景标签

`教程课程` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: ## 教程
> L7: - 准备数据：开源软件 FFmpeg 生成模型使用图片数据集
> L8: - 处理图片数据，构建向量索引：使用 Redis 构建轻量的向量数据库应用：图片搜索引擎（一）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bb984206a6f7` · [字段定义](../../DATASET.md)*
