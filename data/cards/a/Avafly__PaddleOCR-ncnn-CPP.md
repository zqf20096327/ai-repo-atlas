# Avafly/PaddleOCR-ncnn-CPP

⭐ 111 · C++ · MIT · 推送 2026-11-07 · [GitHub](https://github.com/Avafly/PaddleOCR-ncnn-CPP) · 个人维护

**PP-OCRv3/4/5/6 的 C++ ncnn 推理实现，供本地部署文字识别**

参考官方 PaddleOCR 项目实现的 C++ 版本，使用 ncnn 推理框架运行 PP-OCRv3/v4/v5/v6 系列模型，覆盖 DB 文本检测与 CRNN 识别流程。通过 config.json 配置模型与参数（含 FP16 开关），Release 页提供含模型与测试图片的完整归档，可直接以命令行对图片执行 OCR。README 给出 7 个模型档位在 CPU 上的延迟与峰值内存基准，声明已在 macOS、Debian、Windows 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 PP-OCRv3/v4/v5/v6 多个模型档位（mobile/server/tiny/small/medium）
- 基于 ncnn 推理，附 CPU 延迟与峰值内存基准表
- config.json 可开关 FP16
- Release 页提供含模型与图片的完整运行归档

## 适用场景

- 在无 Python 环境的 C++ 工程里集成 PP-OCR 文字识别
- 在 CPU/服务器环境本地运行 OCR 并参考基准选择模型档位
- 跨平台部署 OCR demo

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L1: This repository provides C++ implementations of PP-OCRv3/4/5/6, inspired by the official PaddleOCR project and using
> L10: ./main ../config.json ../images/ocr_img1.png

## 星数曲线

```mermaid
xychart-beta
    title "Avafly/PaddleOCR-ncnn-CPP 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-11", "2026-11-16", "2026-12-01"]
    y-axis "stars" 110 --> 113
    line [111, 112, 111, 111]
```

2026-10-29 111 → 2026-12-01 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `af1866e21efc` · [字段定义](../../DATASET.md)*
