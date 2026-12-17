# seapoe1809/Health_server

⭐ 49 · Python · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/seapoe1809/Health_server) · [官网](https://seapoe1809.pythonanywhere.com/login) · 个人维护

**Linux 自托管的个人健康记录管理助手，本地 LLM 生成健康洞察**

自托管于 Linux 的个人健康服务器：以 FHIR R4 格式记录基本信息，支持上传、加密、压缩健康文件，按 AI 元数据索引 DICOM/XML 文件；内置 Darnabot，通过本地 Ollama 运行 gemma3:4b 对结构化与非结构化 RAG 存储的病历进行问答，并基于 USPTF 生成健康筛查建议。附带体重/血压/血糖追踪、IBS、免疫护照等可选模块，支持 QR 码/邮件/链接按需分享加密数据。项目处于早期 beta，声明安全性与用户自身计算机相当，不能替代医生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 病历以 FHIR R4 格式存储，AI 元数据索引 DICOM/XML 文件
- 本地 Ollama + gemma3:4b 驱动的 Darnabot 病历 RAG 问答
- 基于 USPTF 的健康筛查建议与症状日志（可导出 PDF 分享）
- 加密文件分享门户，支持 QR 码/邮件/链接按需共享

## 适用场景

- 在家自托管聚合分散于 EHR、健身应用、可穿戴设备的健康数据
- 就诊新医生时按需分享加密健康档案
- 本地 AI 问答自己的病历并获取年龄对应的筛查建议
- 隐私敏感人群在本地管理健康数据不上传云端

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L60:  1. ask questions of your medical records that is stored as structured and unstructured RAG
> L104: Darnahi is a self hosted app that allows you to securely self manage your medical records and can provide personal
> L111: - It analyzes your health information using natural language processing and AI.

## 星数曲线

```mermaid
xychart-beta
    title "seapoe1809/Health_server 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-12-12 49 → 2026-12-17 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `58e6cba6ede9` · [字段定义](../../DATASET.md)*
