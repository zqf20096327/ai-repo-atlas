# bentoml/BentoOCR

⭐ 60 · Python · 推送 2026-11-09 · [GitHub](https://github.com/bentoml/BentoOCR) · [官网](https://bentoml.com) · 组织维护

**示例项目：把 OCR 模型部署为在线推理 API 端点**

BentoML 官方示例项目，演示如何用 BentoML Service 将 OCR 模型提供为 HTTP 推理服务：接收图片输入，返回识别出的文本。示例默认使用 EasyOCR，也可替换为其他 OCR 模型；通过 import_model.py 将模型导入 BentoML Model Store，再以 bentoml serve 启动服务。暴露 detect（返回文本区域及边界框坐标）与 classify（返回文本与置信度）两个端点，可用 Swagger UI、cURL 或 Python 客户端调用，服务默认运行在 localhost:3000。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 detect 端点：返回文本区域及边界框坐标
- 提供 classify 端点：返回文本与置信度分数
- 示例使用 EasyOCR，支持替换为其他 OCR 模型
- 基于 BentoML Model Store 管理模型导入

## 适用场景

- 把 OCR 模型快速搭成本地推理 API 服务
- 学习 BentoML 模型服务化的示例流程
- 对图片批量提取文本与位置信息

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: This is a BentoML example project that demonstrates how to serve an OCR model. It accepts images as input and return
> L35: - `detect`: Takes an image as input and returns a list of detected text regions. Each detection includes the extrac

## 星数曲线

```mermaid
xychart-beta
    title "bentoml/BentoOCR 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-10-29 60 → 2026-12-01 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `da7ee9595b6b` · [字段定义](../../DATASET.md)*
