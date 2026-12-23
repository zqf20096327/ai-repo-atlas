# Lair-ai/lair

⭐ 67 · Shell · GPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/Lair-ai/lair) · [官网](https://dev.lair-ai.it) · 组织维护

**企业自托管私有 AI 基础设施：在自有服务器运行模型、RAG 与自动化**

基于 Kubernetes 的私有 AI 部署平台，一键安装 OpenWebUI、Ollama、N8N、ComfyUI、Tika 等组件，提供聊天界面、本地模型推理、RAG 文档索引、图像生成与 400+ 集成的工作流自动化。支持单节点 MicroK8s 与托管 K8s（OVH MKS、EKS、GKE、AKS）路径，无 GPU 时可接入外部开源模型服务商，并内置 Velero 备份与 SSO 登录。面向需要数据主权与合规的组织，如医疗、金融、政府部门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一安装向导（setup.sh）自动检测环境并引导部署
- 组件涵盖 OpenWebUI、Ollama、N8N、ComfyUI、Tika、MinIO 等
- 支持 NVIDIA Jetson 与 DGX Spark 边缘/桌面部署
- Velero 备份恢复、SSO（Azure AD/Google/OIDC）与企业级基础设施组件

## 适用场景

- 在自有服务器上搭建团队私有 AI 聊天与知识库
- 将 AI 工作流连接 ERP/CRM 等业务系统
- 边缘场景在数据产生地本地运行 AI

## 场景标签

`工作流自动化` `RAG` `图像生成` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L4:  LAiR is the complete private AI stack you self-host: models, automation and tools running entirely on your own serv
> L19: Lair enables organizations to deploy **private AI infrastructure** with comprehensive **process automation capabili
> L101: |**OpenWebUI**|Private ChatGPT-like interface with RAG and extended features|`ai.hostname.local`|

## 星数曲线

```mermaid
xychart-beta
    title "Lair-ai/lair 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-21", "2026-12-23"]
    y-axis "stars" 66 --> 69
    line [67, 68, 67, 67]
```

2026-11-24 67 → 2026-12-23 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2371eace2427` · [字段定义](../../DATASET.md)*
