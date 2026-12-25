# Zubair-eng-web/Grocery_detection_item

⭐ 7 · Python · 推送 2026-12-15 · [GitHub](https://github.com/Zubair-eng-web/Grocery_detection_item) · 个人维护

**个人杂货库存管理应用：拍照识别商品、跟踪保质期与消耗**

前后端分离的杂货库存系统：FastAPI+SQLite 后端与 Next.js 14 前端，覆盖仪表盘、库存、购物清单、过期追踪、浪费记录、营养、食谱匹配与分析报表。识别部分提供多种检测模式：本地 YOLOv8（COCO 约 10 类）、默认的 YOLO-World+CLIP 两阶段本地检测（约 80 类，CPU 运行）、可选的 Google Gemini 云端模式，以及 Tesseract OCR 读取保质期。货币为 PKR，预置 DEMO 数据，Windows PowerShell 脚本启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO-World + CLIP（ViT-B/32）两阶段本地检测约 80 类商品，CPU 运行无需联网
- 可选 Gemini 云端识别模式，与本地结果合并，失败重试 3 次
- Tesseract OCR 从标签照片读取保质期日期
- CSV 导入、DEMO 数据清除与数据库备份脚本

## 适用场景

- 拍照扫描杂货并确认后存入库存清单
- 跟踪食品保质期、新鲜度与浪费情况
- 分析一段时间内的采购与消费支出

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Grocery detection, inventory, expiry and freshness tracking.
> L90: - **Local YOLO** (YOLOv8, CPU): private, runs on this PC. The pretrained COCO model knows only apple, banana, orang
> L98: - Runs on this PC (CPU), no internet and no billing. Detects about 80 classes: vegetables (tomato, potato, onion, o

## 星数曲线

```mermaid
xychart-beta
    title "Zubair-eng-web/Grocery_detection_item 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-20 7 → 2026-12-25 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `662dac36714e` · [字段定义](../../DATASET.md)*
