# DivitMittal/Zesta-Car-App

⭐ 23 · Jupyter Notebook · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/DivitMittal/Zesta-Car-App) · [官网](https://deepwiki.com/DivitMittal/Zesta-Car-App) · 个人维护

**用手机扫描车牌实时获取车辆信息的跨平台应用**

Zesta 是一个跨平台（iOS/Android/Web）移动应用：调用手机相机拍摄车牌，图像经 base64 通过 WebSocket 发送到 Node.js 后端，后端调用 Python 脚本执行车牌检测与文字识别，返回车牌号及车辆信息。ML 部分使用 Ultralytics YOLO 做车牌检测、EasyOCR 做文字识别、OpenCV 做图像处理。项目当前为 MVP，规划接入印度 RTO Parivahan 数据库、罚单查询、保险/PUC 状态核验等功能。采用 AGPL-3.0-only 许可，因其依赖 AGPL 的 Ultralytics。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YOLO 车牌检测 + EasyOCR 文字识别的实时识别链路
- Expo/React Native 覆盖 iOS、Android、Web 三端
- WebSocket 实现客户端与服务器双向实时通信
- README 内嵌 Graphviz 源码可重新生成架构图

## 适用场景

- 用手机拍车牌即时获取车辆信息
- 扫描车牌识别车牌号码文本

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L19: Zesta is a cross-platform mobile application that allows you to scan a vehicle's license plate and get information 
> L21: The backend is powered by a Node.js server that communicates with a Python script. The Python script uses a deep le
> L63: // Python -> YOLO [label=" Detect Plate "];

## 星数曲线

```mermaid
xychart-beta
    title "DivitMittal/Zesta-Car-App 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-26 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `62ee1413770c` · [字段定义](../../DATASET.md)*
