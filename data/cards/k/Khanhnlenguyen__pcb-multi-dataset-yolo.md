# Khanhnlenguyen/pcb-multi-dataset-yolo

⭐ 3 · Jupyter Notebook · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Khanhnlenguyen/pcb-multi-dataset-yolo) · [官网](https://khanhnlenguyen.github.io/pcb-multi-dataset-yolo/web/) · 个人维护

**浏览器端 PCB 六类缺陷检测工具与多源数据修正流程**

深度学习课程项目：合并四套 PCB 缺陷数据集，训练 YOLO11n 等 YOLO 系列模型检测六类缺陷，并审计数据质量问题——自动修复错位标注、按电路板划分数据集避免泄漏、交叉评估四类图像来源。提供浏览器内 Web 检测界面（ONNX Runtime Web，图像不上传）、与基准板比对模式、批量检测与打分小游戏。识别部分无需 PyTorch，仅 ONNX 推理；模型在 2 核 CPU 上训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内运行 ONNX 推理，图像不外发且可离线使用
- 检测到标注错位（91% PKU 图像）并提供自动修复工具
- 提供四种检测模式：单图、基准板比对、批量检测、人机对战
- 数据血缘追溯与 t-SNE 图像聚类等数据审计产出

## 适用场景

- 在浏览器里检测 PCB 照片上的六类缺陷并导出检查单
- 复现多源 PCB 数据集的合并、清洗与交叉评估流程
- 比对被检板与基准板定位差异区域

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L16: Dự án phát hiện và phân loại sáu loại lỗi trên ảnh bo mạch in (PCB). Bài giữa kỳ môn Học sâu đã gộp bốn bộ dữ liệu,
> L212: Mọi thứ chạy trong trình duyệt bằng ONNX Runtime Web, ảnh không gửi đi đâu. Mở một lần rồi thì dùng được cả khi mấ
> L224: python -m pcbyolo.detector web/samples/bo-thieu-lo.jpg --out ket_qua.jpg

## 星数曲线

```mermaid
xychart-beta
    title "Khanhnlenguyen/pcb-multi-dataset-yolo 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7a26a4dda9f5` · [字段定义](../../DATASET.md)*
