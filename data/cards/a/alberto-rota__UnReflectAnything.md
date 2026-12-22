# alberto-rota/UnReflectAnything

⭐ 45 · Jupyter Notebook · 推送 2026-12-09 · [GitHub](https://github.com/alberto-rota/UnReflectAnything) · [官网](https://alberto-rota.github.io/UnReflectAnything/) · 组织维护

**研究者与开发者：移除 RGB 图像高光的模型库**

输入任意 RGB 图像并去除镜面高光、输出漫反射图像的 Python 包，训练方式为合成高光并在 DINOv3 特征空间监督。适用于自然室内图像与手术/内窥镜数据。提供 CLI（inference/download/verify 等子命令）与 Python API，权重与样例图像托管在 HuggingFace；v1.0.2 预训练权重尚未正式发布（pretrained 默认为 False）。开发者可克隆仓库安装依赖进行训练与贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 合成高光并在 DINOv3 特征空间监督的训练机制
- CLI 与 Python API 双接口，支持图像反射移除推理
- 基于物理的高光合成（多光源、bloom 光晕、传感器裁剪）
- MLCP 训练实验追踪，支持 MCP 客户端实时控制

## 适用场景

- 去除内窥镜/手术图像中的高光以辅助后续分析
- 对自然室内照片做镜面反射移除
- 训练自定义高光去除模型并在 W&B/MLCP 中追踪实验

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: UnReflectAnything inputs any RGB image and removes specular highlights, returning a clean diffuse-only output. We t
> L105: |`inference`|Run inference on image(s) to remove reflections|`ura inference /path/to/images -o /path/to/output`|

## 星数曲线

```mermaid
xychart-beta
    title "alberto-rota/UnReflectAnything 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-22"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 43, 44, 45, 45]
```

2026-11-23 42 → 2026-12-22 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f989530db557` · [字段定义](../../DATASET.md)*
