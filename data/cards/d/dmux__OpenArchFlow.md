# dmux/OpenArchFlow

⭐ 34 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/dmux/OpenArchFlow) · [官网](https://openarchflow.cloud) · 组织维护

**面向云架构师的自然语言生成 AWS 架构图 PWA**

浏览器端 Progressive Web App：将自然语言描述转换为可交互的 AWS 架构图，可导出 Terraform，并一键部署到本地 AWS 模拟器（MiniStack）进行测试，全程无需 AWS 账号。AI 引擎支持三种后端：Gemini 云端模型、AWS Bedrock（SSO 或 Access Key 认证、多模型家族动态发现）、浏览器内 WebLLM 运行 Phi-3。附带成本估算（AWS Price List API）、P2P 实时协作（WebRTC + E2EE）、Google Drive 同步，以及从真实 AWS 账户扫描 24 类服务导入为图。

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

- 多 Provider AI 引擎：Gemini 云端 / AWS Bedrock / 浏览器内 WebLLM（Phi-3）
- 从自然语言生成图并导出 Terraform，支持增量修改与 Diagram Chat
- 部署图到本地 AWS 模拟器 MiniStack（localhost:4566），支持 S3/Lambda/DynamoDB 等 13 类资源
- 扫描真实 AWS 账户，依据 ARN 引用自动推断资源连接关系

## 适用场景

- 用自然语言快速画出 AWS 架构图并导出 Terraform
- 在本地模拟器上验证架构设计而无需云端账号
- 扫描现有 AWS 账户生成资源拓扑图
- 为架构提案生成实时成本估算清单（BOM/CSV）

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L22: OpenArchFlow is an **open-source Progressive Web App** designed for cloud architects, DevOps engineers, and develop
> L64: - **Cloud AI (Gemini)**: Choose between **Gemini 2.0 Flash** (fastest), **Gemini 2.5 Flash** (balanced, default), o
> L66: - **Local AI (WebLLM)**: Privacy-focused, runs Phi-3 entirely in your browser via WebGPU.

## 星数曲线

```mermaid
xychart-beta
    title "dmux/OpenArchFlow 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-11-29", "2026-12-02", "2026-12-11"]
    y-axis "stars" 29 --> 35
    line [30, 32, 33, 34, 34]
```

2026-11-12 30 → 2026-12-11 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c4a9cf45ce7e` · [字段定义](../../DATASET.md)*
