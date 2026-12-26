# dhane1210/mindful-nlp-service

⭐ 8 · Python · 推送 2026-12-08 · [GitHub](https://github.com/dhane1210/mindful-nlp-service) · 个人维护

**为 Mindful 心理健康平台提供 MentalBERT 文本分类推理的 HTTP API 服务**

独立部署的 NLP 推理服务，使用微调后的 MentalBERT 模型将文本分类到 13 个心理健康相关类别（ADHD、抑郁、焦虑等），返回类别标签与置信度分数。以 Flask 提供 REST API（/predict 与 /health），支持 CPU 推理、版本固定的本地模型工件离线推理、输入验证与容器化运行，通过 Docker Compose 与 Go Task 启停。模型权重不含在仓库中，需授权访问模型工件；README 声明输出为信息性分类，不构成临床诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MentalBERT 多分类推理，13 个心理健康类别标签与置信度分数
- REST 推理 API（/predict、/health）由 Spring Boot 后端消费
- 版本固定的 Hugging Face 模型工件支持离线 CPU 推理
- 容器化执行：非 root 运行、只读模型缓存挂载

## 适用场景

- 为心理健康平台的后端提供文本分类推理服务
- 在离线环境下用本地模型工件运行分类推理
- 需要标准化健康检查与自动化契约测试的推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: The service uses a fine-tuned MentalBERT transformer model to classify text into mental health-related categories.
> L15: Built with Python, Flask, PyTorch, and Hugging Face Transformers, the service exposes an HTTP inference API consume
> L25: - REST-based inference API

## 星数曲线

```mermaid
xychart-beta
    title "dhane1210/mindful-nlp-service 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-19 8 → 2026-12-26 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7bdb4135d18e` · [字段定义](../../DATASET.md)*
