# Adityachoudhary67/Nutrisafe-ai

⭐ 4 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Adityachoudhary67/Nutrisafe-ai) · 个人维护

**本地优先的健康分析应用：餐食照片分析、化验单解读与医疗资源查找**

基于 FastAPI 与 SQLite 的本地优先健康应用，包含可插拔 AI 层（默认 Gemini，可选 DeepSeek 或 OpenAI 兼容 FreeLLMAPI 网关）。功能：上传餐食照片识别菜品并估算营养成分；上传化验单图像/PDF 提取检验项目、标记超范围值；通过 OpenStreetMap 查找 3 km 内医院诊所药房；带 SOS 本地告警流程。未配置 AI 密钥时分析接口返回 503 且不产出样例数据。README 声明非医疗设备、不诊断不派送救援。支持 Termux 在 Android 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 餐食照片识别与营养估算，结果本地存储
- 化验单提取与超范围值标记，PII 清洗、不做诊断
- ai_providers.py 统一管理模型 ID、密钥、超时、重试与结构化错误
- 本地优先：SQLite 存储、无鉴权无队列的单 Uvicorn 进程架构

## 适用场景

- 用手机（Termux）拍照分析一餐的营养成分
- 上传体检化验单让 AI 标出异常指标并建议就诊科室
- 查找附近 3 km 内真实医院、诊所与药店

## 场景标签

`文档解析` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L10: NutriSafe AI is a local-first health-insight application built with **FastAPI**,
> L59: |**Food intelligence**|Upload a meal photo; the AI identifies the dish, estimates the portion and returns calories,
> L60: |**Lab interpretation**|Upload a report image or PDF; the AI extracts every test name, value, unit and reference ra

## 星数曲线

```mermaid
xychart-beta
    title "Adityachoudhary67/Nutrisafe-ai 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ca37c8104cf0` · [字段定义](../../DATASET.md)*
