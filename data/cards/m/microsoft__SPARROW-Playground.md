# microsoft/SPARROW-Playground

⭐ 17 · Jupyter Notebook · MIT · 推送 2026-12-07 · [GitHub](https://github.com/microsoft/SPARROW-Playground) · [官网](https://microsoft.github.io/SPARROW-Playground/) · 组织维护

**供数据科学家试用微软生物多样性 AI 模型的笔记本集**

微软 AI for Good Lab 的生物多样性工具试用场：一组 Jupyter 笔记本与小脚本，加载相机陷阱图像、视频或声音文件，运行 MegaDetector 检测、区域物种分类器、鸟类声学识别与 BioCLIP 嵌入搜索，支持网页/RTSP 实时检测与 MegaDetector JSON/COCO/CSV 导出。所有示例调用公开的 sparrow_engine API（Rust+ONNX Runtime 推理引擎，含 82 个模型的 zoo）。仓库本身不训练模型，微调代码已迁至各模型专属仓库；旧 Pytorch-Wildlife 包停在 1.3.1 且不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13+ 个笔记本覆盖图像检测、物种分类、声学、视频、嵌入搜索与实时检测
- 基于 Rust/ONNX Runtime 的 sparrow_engine，含 82 个模型的模型动物园
- 结果可导出 MegaDetector JSON、COCO 或 CSV
- 另有 CLI、Docker HTTP 服务与 C 库接口

## 适用场景

- 在相机陷阱图像中检测动物、人与车辆并分类到物种
- 从鸟类录音中识别物种
- 用 BioCLIP 嵌入做图像相似度比较与检索
- 将笔记本代码复制到自己的生态学项目中复用

## 场景标签

`目标检测` `语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L18: SPARROW Playground is where you try out the biodiversity tools from the Microsoft AI for Good Lab.
> L25: - find animals, people and vehicles in camera-trap images and videos with MegaDetector;
> L34: Nothing here trains models. The playground only runs them.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SPARROW-Playground 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `50075a334363` · [字段定义](../../DATASET.md)*
