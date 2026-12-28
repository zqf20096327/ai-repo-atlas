# podtyazhki1337/Cyto-Nucs-Stardist-2D-3D

⭐ 14 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/podtyazhki1337/Cyto-Nucs-Stardist-2D-3D) · [官网](https://doi.org/10.64898/2026.12.11.771006) · 个人维护

**2D/3D 嵌套实例分割模型库：细胞核-细胞等父子对象联动分割**

基于 StarDist 的分层实例分割框架，用共享编码器与逐层解码器生成各层 object proposal，经提示引导的掩码细化网络预测单个对象掩码并打质量分，再按重叠份额将子对象（如细胞核）链接到父对象（如细胞），支持三层及更多层级的链式处理与部分标注训练。提供论文预训练模型（TissueNet、HeLaCytoNuc、BBBC020、KiTS23 等），Docker 或 Python 环境运行；NVIDIA GPU 推荐，CPU 推理可行但慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌套对象分割与父子链接（每层实例掩码 + 子→父映射 JSON）
- 提示引导的掩码细化，掩码不限于星凸形状
- 支持部分标注训练与三层及以上层级
- 提供 7 个论文预训练模型，从 Hugging Face 下载

## 适用场景

- 分割显微镜图像中的细胞与细胞核并建立对应关系
- CT 影像中分割肾脏及其内部肿块的层级结构
- 标注数据不完整时训练层级分割模型

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L11: CytoNucs segments objects that lie inside other objects (nuclei inside cells, tumours inside kidneys, nucleoli insi
> L82: 1. **Proposals.** A shared U-Net predicts, for every level, a StarDist object probability and star-convex ray
> L88: 3. **Nesting.** A nucleus prompt yields the nucleus and the cell that contains it; cell prompts find the remaining

## 星数曲线

```mermaid
xychart-beta
    title "podtyazhki1337/Cyto-Nucs-Stardist-2D-3D 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 15
    line [10, 12, 13, 14, 14]
```

2026-12-21 10 → 2026-12-28 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6c9c7a21150c` · [字段定义](../../DATASET.md)*
