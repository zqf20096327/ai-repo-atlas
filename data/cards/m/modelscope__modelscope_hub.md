# modelscope/modelscope_hub

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/modelscope/modelscope_hub) · 组织维护 · 中文 README

**连接 ModelScope Hub 的官方 Python SDK 与 CLI，管理模型数据集**

ModelScope Hub 的官方 Python 客户端，通过统一 HubApi 类与 ms-hub CLI 对模型、数据集、Studio 空间、技能与 MCP 服务器进行下载、上传与管理。下载侧提供断点续传、并行分块、重试退避、SHA256 校验与多进程文件锁；v0.7.0 起支持将 huggingface_hub 调用重定向到 ModelScope，并支持从 ModelScope 加载优化 kernels。以 PyPI 包分发，要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口管理模型、数据集、Studio、技能与 MCP 服务器
- 下载支持 HTTP Range 断点续传、并行分块与 SHA256 完整性校验
- hf extra 可将 huggingface_hub 调用重定向到 ModelScope
- 全生命周期 CLI：下载、上传、部署、密钥管理与缓存检查

## 适用场景

- 从命令行批量下载 ModelScope 上的模型与数据集快照
- 向 ModelScope Hub 上传和管理模型仓库
- 将现有 huggingface_hub 调用重定向到 ModelScope 端点

## 场景标签

 · 领域:AI 开发工具/模型托管平台客户端

## 证据(README 行号)

> L1: The official Python SDK & CLI for ModelScope Hub — download, upload, and manage AI assets from one unified interface
> L14: `modelscope-hub` connects your code to the ModelScope ecosystem — models, datasets, Studio spaces, skills, and MCP 
> L20: - **Deep ecosystem integration** — seamless access to 100K+ models and datasets on ModelScope Hub; works with the `

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/modelscope_hub 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `81754efa5205` · [字段定义](../../DATASET.md)*
