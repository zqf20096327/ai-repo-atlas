# seapoe1809/Health_server

⭐ 50 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/seapoe1809/Health_server) · [官网](https://seapoe1809.pythonanywhere.com/login) · 个人维护

**Linux 自托管的个人健康记录管理助手，本地 LLM 生成健康洞察**

运行在个人 Linux 计算机上的 Flask Web 应用（端口 3001），用于存储、索引个人医疗记录（FHIR R4 格式），支持上传 DICOM/XML 文件并加密压缩。通过本地运行的 Ollama + gemma3:4b 提供 Darnabot 问答（基于 RAG）、基于 USPTF 的健康筛查建议、症状记录等。可选模块涵盖健康指标追踪、IBS 管理、免疫护照、远程访问与加密分享。README 明确声明处于 beta 早期、非医生替代品，仅限 Linux/Debian/Ubuntu 环境部署。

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

- 以 FHIR R4 格式存储用药清单与病史
- Darnabot 基于结构化与非结构化 RAG 回答本地健康记录相关问题
- 文件上传后由 AI 元数据索引，支持 DICOM/XML 查看与加密压缩分享
- 可选模块：体重/血压/血糖追踪、FODMAP 引擎、Tailscale 远程访问

## 适用场景

- 在个人电脑上集中管理多年分散在各医疗机构的健康记录
- 就医时通过 QR 码/邮件/链接按需分享加密健康数据
- 离线环境下向本地 AI 助手提问自己的病史信息

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L14: Imagine having your health records from 5 years ago at your fingertips! 🗂️ Darnahi is powered by AI, allowing you t
> L60: New and improved Darnabot, Darnahi's AI engine
> L106: Darnahi is a self hosted app that allows you to securely self manage your medical records and can provide personal

## 星数曲线

```mermaid
xychart-beta
    title "seapoe1809/Health_server 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-12 49 → 2027-01-01 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af4526dfc456` · [字段定义](../../DATASET.md)*
