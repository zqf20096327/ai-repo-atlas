# Alqudimi/FitSense

⭐ 18 · JavaScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/FitSense) · 个人维护

**从全身照估算身体尺寸并推荐服装尺码的网页应用**

前后端分离的网页应用：用户上传全身照，后端用 FastAPI 调 MediaPipe 姿态估计（model_complexity=2）与 OpenCV/NumPy 计算，输出身高、肩宽、胸围、腰围、臀围、躯干长度等估算值，并按内置 XS–XXL 尺码表给出尺码建议；图像不做服务器存储。前端为 React+Vite+Tailwind，支持拖拽上传 JPG/PNG，经代理访问后端 /analyze 接口。README 说明结果是估计值，品牌间尺码可能存在差异，fallback 校准模式下精度更低。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MediaPipe 姿态估计计算肩宽/腰围/胸围/臀围/身高/躯干长度
- 按内置 XS–XXL 尺码表输出尺码推荐与尺码对照表
- 拖拽上传 JPG/PNG 全身照，图像不在服务器存储
- React+Vite 前端与 FastAPI 后端分离架构

## 适用场景

- 网购前上传全身照获取自己的身体尺寸估算
- 根据胸围腰围臀围数据得到服装尺码建议
- 本地部署一个虚拟试衣测量服务

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: The Virtual Fitting Room is a web application that uses artificial intelligence to analyze a full-body image and pro
> L9: * **AI-Powered Measurement Analysis:** The system calculates key body measurements (such as **shoulder width**, **wa
> L10: * **Size Recommendations:** It provides a recommendation for the most suitable clothing size based on an internal s

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/FitSense 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-09 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6a94c53b8def` · [字段定义](../../DATASET.md)*
