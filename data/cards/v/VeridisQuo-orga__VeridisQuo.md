# VeridisQuo-orga/VeridisQuo

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/VeridisQuo-orga/VeridisQuo) · [官网](https://huggingface.co/spaces/Gazeux33/veridisquo-deepfake-detection) · 组织维护

**检测深度伪造视频并高亮篡改区域的混合模型与 API 应用**

提供空间流（EfficientNet-B4）+ 频率流的混合检测系统，对视频逐帧输出 FAKE/REAL 二分类与置信度，并支持生成 GradCAM 可视化标示篡改区域。训练数据基于 Kaggle 的 FaceForensics++ (C23) 数据集预处理为 71.6 万张人脸图像。项目提供 REST API（/api/v1/analyze）、Web 前端与 HuggingFace 在线 Demo，通过 git clone 源码 + uv 管理器运行，CUDA 为可选加速项。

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

- 空间+频率双流混合架构，共 25.05M 参数
- GradCAM 可视化标示每帧篡改区域
- REST API 接受 MP4/AVI/MOV/MKV/WEBM 视频输入
- 提供 HuggingFace Space 在线试用与模型权重下载

## 适用场景

- 检测视频是否存在深度伪造并获取置信度
- 查看 GradCAM 高亮的篡改区域辅助取证分析
- 通过 API 将深度伪造检测集成到自有系统

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: A state-of-the-art neural network designed to **detect deepfake videos** and **highlight the altered areas** in each
> L44: |**Output**|Binary (FAKE/REAL) + confidence|

## 星数曲线

```mermaid
xychart-beta
    title "VeridisQuo-orga/VeridisQuo 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-14", "2026-12-19"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-20 67 → 2026-12-19 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a63ff06228df` · [字段定义](../../DATASET.md)*
