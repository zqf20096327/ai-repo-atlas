# Silentzx2/ForMesh3D

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Silentzx2/ForMesh3D) · [官网](https://formesh3d-preview.netlify.app/workspace/generate) · 个人维护

**自托管 AI 3D 资产工作台：生成、处理、绑定并导出 3D 模型**

自托管的 3D 资产创作平台，前端为 Next.js Studio，后端为 FastAPI 与调度器，通过模型目录（models.yaml）管理图像转 3D 生成、贴图、AI 重拓扑、UV 展开、语义分割、自动绑骨与烘焙等流程。提供 3D 视口检查 OBJ/GLB/FBX/STL/PLY 网格、节点式 DAG 工作流编辑器、SSE 流式对话的 Agent 模式（OpenAI 兼容端点）及 FastMCP 服务器集成。要求 Linux、Python 3.10 与 Node/Bun 环境；GPU 推理需 NVIDIA 驱动，也提供 CPU 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像转 3D 生成、贴图、重拓扑、UV 展开、分割、自动绑骨一体化工作区
- 节点式 DAG 工作流（formesh3d.workflow v1），支持 IMAGE/MESH/TEXT 类型端口
- Agent 模式（Beta）：流式对话、工作区附件、破坏性操作单次审批
- 暴露 FastMCP 服务器，可由 AI 客户端经 Bearer token 接入

## 适用场景

- 从图片生成并精修可用于游戏引擎的 3D 资产
- 在本地 GPU 工作站搭建可控的 3D 生产管线
- 通过节点工作流串联生成、烘焙与导出多阶段流程
- 用 MCP 客户端远程调用平台的生成与处理工具

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Self-hosted AI 3D asset studio
> L30: |**Generation & Textures**|Image-to-3D generation, image-guided texturing, and YAML-driven model parameter controls
> L36: |**Agent Mode (Beta)**|Hosted OpenAI-compatible chat assistant (`/workspace/agent`, `/c/<id>`) with streaming tools

## 星数曲线

```mermaid
xychart-beta
    title "Silentzx2/ForMesh3D 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-29"]
    y-axis "stars" 10 --> 17
    line [11, 12, 14, 15, 16, 16]
```

2026-11-30 11 → 2026-12-29 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1d5aec49c1e4` · [字段定义](../../DATASET.md)*
