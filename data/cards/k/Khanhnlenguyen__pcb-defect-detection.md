# Khanhnlenguyen/pcb-defect-detection

⭐ 3 · JavaScript · 推送 2026-12-25 · [GitHub](https://github.com/Khanhnlenguyen/pcb-defect-detection) · [官网](https://khanhnlenguyen.github.io/pcb-defect-detection/) · 个人维护

**浏览器端 YOLOv8 识别 PCB 板 10 类缺陷的学生课程项目**

胡志明市工业大学深度学习课程小组项目：用 YOLOv8 检测 PCB 图像中 10 类缺陷（短路、毛刺、断路、缺孔等），输出缺陷框、类别与置信度。项目修正了数据集标签错位、重复与划分泄漏问题，按整板样本划分训练/验证/测试集；对整板图做 16 宫格切分与四方向推理，用 Weighted Boxes Fusion 合并结果。模型转 ONNX 后经 onnxruntime-web 在浏览器离线运行，附带成绩判定、批量检测、3D 查看与找错小游戏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器端推理：ONNX 导出后经 onnxruntime-web 运行，无需服务器
- 整板图 16 宫格切分（226×226、重叠 25%）+ 四方向推理 + Weighted Boxes Fusion 合并
- 数据集审计：修正类别表错位、剔除 660 张标签偏移与重复/泄漏图像
- 同时提供 CPU（约 5.3 小时）与 Kaggle GPU 训练流程及 notebook

## 适用场景

- 对 PCB 近景或整板照片定位并分类 10 类常见缺陷
- 在浏览器本地离线批量检测电路板图像并输出检测报告
- 学习 YOLOv8 目标检测的数据清洗、训练与 Web 部署完整流程

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Tìm vị trí và gọi tên 10 loại lỗi trên bo mạch in bằng YOLOv8, chạy ngay trên trình duyệt**
> L50: - **Ứng dụng web không cần máy chủ**: có phán định đạt hay loại, kiểm tra hàng loạt, in phiếu kiểm tra, xem 3D, trì
> L147: YOLOv8n [2] kế thừa ý tưởng một giai đoạn của YOLO [1]: một lần chạy cho ra cả khung lẫn tên lớp. Mạng xương sống 

## 星数曲线

```mermaid
xychart-beta
    title "Khanhnlenguyen/pcb-defect-detection 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3f029ce0bd7a` · [字段定义](../../DATASET.md)*
