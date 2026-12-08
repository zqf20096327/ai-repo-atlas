# lets-mica/mica-ai

⭐ 35 · Java · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/lets-mica/mica-ai) · [官网](https://www.dreamlu.net) · 组织维护 · 中文 README

**给 Java 工程师的纯 ONNX Runtime AI 推理库，免 Python 集成识别能力**

面向 Java 生态的 AI 推理库集合，包含 14 个互不依赖的能力模块：人脸检测/特征/活体、文件类型识别（Magika 复刻）、中国车牌识别、文档版面分析、抠图、人像分割、目标检测、多目标跟踪、文档矫正、超分、方向分类、验证码识别、条码解码。全部通过 ONNX Runtime 推理，不依赖 Python 进程；提供 14 个 Spring Boot Starter 与零 Spring 的 core 模块；23 个模型文件随仓库分发但不打包进 jar，路径需显式配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个能力模块覆盖人脸、车牌、版面分析、抠图、检测跟踪等，纯 Java 8+ 实现
- ONNX Runtime 推理，无需 Python 进程；CPU/GPU（CUDA）可切换
- 官方 Spring Boot Starter，YAML 配置注入引擎 Bean
- 模型随仓库分发，克隆即用，路径显式配置并 fail-fast 提示

## 适用场景

- 在 Spring Boot 项目里做人脸识别门禁/考勤，配合 Milvus/pgvector 做 1:N 检索
- 停车场道闸的中国车牌识别流水线
- 文档图像预处理：角点矫正、版面分析、方向转正、超分
- 商品图/人像去背景、证件照换底生成

## 场景标签

`人脸识别` `目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: ### 让 Java 工程师也能玩转主流 AI 模型 —— **零 Python · 零 PyTorch · 纯 ONNX Runtime**
> L12: > 一行依赖，人脸检测 + 128d Embedding + 活体 + 头像 / 证件卡片提取 + 文件类型识别 + 中国车牌识别 + 文档版面分析 + 通用抠图 + 人像分割 + 通用目标检测 + 多目标跟踪 + 文档角点矫正 
> L74: |能力层|`mica-ai-core` × 14|14 个互不依赖的能力模块，可按需引入|零 Spring、纯 Java 8+；`face` 一个模块含 6 项能力；`barcode` / `track` 纯算法零模型|

## 星数曲线

```mermaid
xychart-beta
    title "lets-mica/mica-ai 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-28", "2026-12-08"]
    y-axis "stars" 27 --> 36
    line [28, 29, 31, 33, 35, 35]
```

2026-11-08 28 → 2026-12-08 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `00fece6941f3` · [字段定义](../../DATASET.md)*
