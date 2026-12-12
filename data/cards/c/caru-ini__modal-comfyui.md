# caru-ini/modal-comfyui

⭐ 58 · Python · 推送 2026-10-31 · [GitHub](https://github.com/caru-ini/modal-comfyui) · 个人维护

**在 Modal 上部署 ComfyUI：自动伸缩与模型管理模板**

提供将 ComfyUI 部署到 Modal 无服务器 GPU 平台的配置模板与脚本：通过 models.py 声明从 Hugging Face 或直链下载的模型并存入 Volume 缓存，依据 workflow_api.json 自动安装所需自定义节点，支持 modal serve 开发模式与 modal deploy 持久化部署。适合需要在云端测试 wan2.2 等视频生成模型的 ComfyUI 用户。依赖 Modal 账号、Python 与 uv，按用量伸缩、闲置缩容到零以控制成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动伸缩，闲置时缩容到零以节省费用
- Modal GPU Snapshots 加速启动
- 模型经 Modal Volumes 跨运行缓存，支持 Hugging Face 与直链来源
- 按 workflow_api.json 自动安装自定义节点，集成 comfy-cli

## 适用场景

- 在云端测试 wan2.2 等视频生成模型
- 需要按需启停、闲置零成本的 ComfyUI 环境
- 集中管理 Hugging Face/civitai 模型与自定义节点

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Run ComfyUI on Modal with auto-scaling, GPU snapshots, and easy model management.
> L76: - **Auto-scaling**: Scales down to zero when not in use to save costs.

## 星数曲线

```mermaid
xychart-beta
    title "caru-ini/modal-comfyui 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-12"]
    y-axis "stars" 52 --> 59
    line [53, 54, 55, 56, 57, 58, 58]
```

2026-11-13 53 → 2026-12-12 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e562f242232e` · [字段定义](../../DATASET.md)*
