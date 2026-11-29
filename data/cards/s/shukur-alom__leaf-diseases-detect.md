# shukur-alom/leaf-diseases-detect

⭐ 154 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/shukur-alom/leaf-diseases-detect) · [官网](https://leaf-diseases-detect5.streamlit.app) · 个人维护

**面向农业场景的叶片病害识别系统，输出病害、严重度与治疗建议**

双接口架构的叶片病害检测系统：FastAPI 后端提供 /disease-detection-file 等 RESTful 端点并自动生成 OpenAPI 文档，Streamlit 前端支持拖拽上传、实时预览与结果展示。核心检测引擎通过 Groq API 调用 Meta Llama Vision 视觉模型（默认 llama-4-scout-17b），上传图片经 base64 编码后返回病害名称、类别、严重度分级（轻/中/重）、置信度百分比、症状清单与治疗建议的 JSON 结构。支持 JPEG/PNG/WebP/BMP/TIFF 格式，单图最大 10MB；需自备 Groq API Key，提供 Vercel/Streamlit Cloud/Railway/Docker/Heroku 部署配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 50+ 种植物病害（真菌、细菌、病毒、虫害、缺素）并评估严重度分级
- 返回结构化 JSON：病害名称、置信度、症状、成因与治疗建议
- FastAPI 后端 + Streamlit 前端双接口，API 自动生成 OpenAPI 文档
- 支持 Vercel、Streamlit Cloud、Railway、Docker、Heroku 多种部署方式

## 适用场景

- 上传田间拍摄叶片照片，获取病害识别与用药建议
- 为农业咨询系统提供病害检测 API 服务
- 按严重度分级筛选需要优先处理的植株

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: An enterprise-grade AI-powered leaf disease detection system featuring a dual-interface architecture: a FastAPI back
> L46: The heart of the system, featuring the **LeafDiseaseDetector Class** which provides advanced AI-powered leaf diseas

## 星数曲线

```mermaid
xychart-beta
    title "shukur-alom/leaf-diseases-detect 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 151 --> 155
    line [152, 153, 152, 153, 154, 154]
```

2026-10-27 152 → 2026-11-29 154（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `480069b2d659` · [字段定义](../../DATASET.md)*
