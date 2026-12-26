# Danshiduzhi/minimax-h3-8g-deploy

⭐ 16 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Danshiduzhi/minimax-h3-8g-deploy) · 个人维护 · 中文 README

**8GB 显存笔记本 GPU 上运行量化版 MiniMax H3 的部署记录**

记录在 RTX 5060 Laptop（8GB 显存、16GB 内存）上通过 ComfyUI 运行社区量化版 MiniMax H3 的 Windows 部署方案。提供 5 个权重文件的固定版本清单与 SHA-256 校验、支持断点续传的下载脚本、Windows 启动 bat、API 提交示例脚本与文生视频/参考视频两种工作流模板。附选型对比表与本机实测耗时数据。模型权重需另行下载，硬件限定 8GB 卡的 INT4 ConvRot 量化组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重文件固定版本 + SHA-256 离线校验，下载支持断点续传
- INT4 ConvRot 量化组合在 8GB 显存 + 内存 offload 跑通
- 提供 API 提交脚本与 ComfyUI 图形界面工作流模板
- 附 5 秒样片约 6 分钟的本机实测耗时记录

## 适用场景

- 在 8GB 显存笔记本 GPU 上本地生成视频
- 下载权重时校验文件完整性并支持断点续传
- 参考选型表选择适合自己显存容量的模型版本

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 在 RTX 5060 Laptop（8 GB 显存、16 GB 内存）上用 ComfyUI 运行量化版 MiniMax H3。仓库保留了 Windows 实验记录、5 个权重文件的固定版本和校验值、启动脚本及两种工作流。模型需另行下
> L25: 社区 150GB 整合包最低要求 **12GB 显存**，8GB 卡不可用。本方案走官方 ComfyUI（v0.30+ 内置 H3 支持）+ 社区量化权重，记录的是本机跑通的组合。

## 星数曲线

```mermaid
xychart-beta
    title "Danshiduzhi/minimax-h3-8g-deploy 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-21 16 → 2026-12-26 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `42f69719ca24` · [字段定义](../../DATASET.md)*
