# HIT-Champion/Signet

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/HIT-Champion/Signet) · [官网](https://signet.htechcs.com) · 组织维护

**自托管开源电子政务核心平台，附越南法令 30/2020 电子办公应用**

三层架构的数字转型开放核心：第一层为无界面核心（Keycloak 身份、APISIX 网关、Hasura、Flowable 工作流、Meilisearch、审计哈希链、ClamAV 杀毒、冷存储）；第二层为 H-P-D-I 四空间界面；首个应用是按越南政府法令 30/2020 管理收发公文的电子办公系统。内置四个本地运行的 AI 助手（OCR 填表、问答、任务指派建议、个人信息脱敏），均可无 LLM 运行，也可用本地 Ollama/Qwen3 或兼容 OpenAI 的外部 API。提供在线演示与四命令源码自部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无界面核心平台，可一条命令（moc app install）接入新应用
- 四大 AI 助手支持无 LLM 纯规则运行；可选本地 Ollama/Qwen3 或 OpenAI 兼容 API
- 哈希链审计日志、QR 码 + SHA-256 验证、ClamAV 文件隔离
- 遵循 NĐ 30/2020 公文流转生命周期与多单位隔离

## 适用场景

- 学校/机关单位按 NĐ 30/2020 规范公文收发与存档
- 自托管数字基础设施，实现单点登录、工作流和文件存储
- 本地 AI 文档 OCR 表单预填与可溯源问答
- 通过 moc app install 接入通知看板、请假审批等应用

## 场景标签

`工作流自动化` `OCR` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L56: - **Tầng 1 — lõi không giao diện:** định danh, cổng API, dữ liệu có cấu trúc và phi cấu trúc, quy trình, lớp tin cậ
> L119: `python3 scripts/moc.py app install apps/bang-tin/app.yaml` đọc manifest của ứng dụng rồi tạo client Keycloak, rou
> L134: AI trong Signet chỉ **gợi ý**, người quyết định; mặc định mọi thứ chạy trên máy chủ của tổ chức, dữ liệu không ra 

## 星数曲线

```mermaid
xychart-beta
    title "HIT-Champion/Signet 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 19 --> 40
    line [20, 38, 39, 39]
```

2026-11-25 20 → 2026-12-24 39（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `b4b2b5bf3292` · [字段定义](../../DATASET.md)*
