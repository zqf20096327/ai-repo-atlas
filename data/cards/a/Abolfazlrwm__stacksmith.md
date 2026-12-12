# Abolfazlrwm/stacksmith

⭐ 6 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Abolfazlrwm/stacksmith) · [官网](https://stacksmith-demo.vercel.app) · 个人维护

**docubot 文档问答平台的一体化自托管部署套件**

StackSmith 是 docubot（自托管文档聊天平台）的生产部署套件：单 VPS 运行，不用 Kubernetes，无云锁定。docubot 支持 PDF/Markdown/纯文本上传，基于 pgvector 做 RAG，回答附带出处引用，支持多用户隔离与多轮对话。StackSmith 打包 nginx、Postgres、Redis 及 Prometheus/Loki/Tempo/Grafana 可观测栈，提供蓝绿发布、加密备份、灾难恢复演练、cosign 镜像签名、SBOM、SLO 与 34 个 ADR。提供 Vercel/Pages 在线演示，完整栈通过 git clone 后 docker-compose 启动。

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

- 12 容器单机架构：边缘→应用→数据→可观测四层
- 蓝绿发布、金丝雀探测与自动回滚，CI 中演练验证
- pg_dump→age 加密→异地备份，含恢复与完整性演练
- 34 个 ADR、28 个 CI 工作流与已声明的稳定接口面

## 适用场景

- 在内网 VPS 上自托管文档问答，语料不出本机
- 为 RAG 应用建立备份、恢复与灾难恢复流程
- 用可观测栈与 SLO 运营一个自托管服务

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L29: > **docubot** is a self-hosted document-chat platform: upload PDFs,
> L36: > **StackSmith** is the production deployment kit for docubot: a single
> L93: - **RAG over pgvector** — semantic search of your corpus using

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/stacksmith 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0cc3975652ba` · [字段定义](../../DATASET.md)*
