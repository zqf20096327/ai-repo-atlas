# beautifulrem/forge-neo-remi

⭐ 2,064 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/beautifulrem/forge-neo-remi) · 个人维护 · 中文 README

**基于 Forge Neo 的 React 界面 AI 图像生成工作台**

Forge Neo 的下游分支，保留其生成引擎、模型目录与 /sdapi/v1 API，将 Gradio 界面替换为 FastAPI 服务器加 React 前端。作业经磁盘队列持久化，重启后历史与待办保留；支持 Anima、Qwen-Image、FLUX、Z-Image、SD 系列等模型家族，内置 ADetailer、ControlNet 等扩展与 REST/WebSocket API。Gradio 类第三方扩展需迁移到 Remi 扩展 API 才能加载。当前为 0.0.x alpha 系列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- React 界面替换 Gradio，FastAPI 服务器与磁盘持久化作业队列
- 支持 Anima、Qwen-Image、FLUX.3、Z-Image、ERNIE-Image、SD 1.x/SDXL、Wan 2.2 等模型家族
- GGUF、FP8、NVFP4、SVDQuant 等格式与逐块 torch.compile 加速
- 版本化扩展 API（remi.ui v1）、REST/WebSocket API 与线性流水线/配方系统

## 适用场景

- 搭建本地 Stable Diffusion 系模型生成图片的工作台
- 通过队列与流水线批量管理和串联生成任务
- 为所加载模型获取 Workflow Advice 参数建议
- 在 Apple Silicon (MPS) 或 ROCm AMD GPU 上运行图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: Forge Neo Remi is a downstream branch of Forge Neo, which itself descends from Forge and the AUTOMATIC1111 WebUI. I
> L25: - **Anima**: 2B, 2.9B, and 3.8B checkpoints, LoRA and ControlNet-LLLite reuse across model sizes, dedicated sampler

## 星数曲线

```mermaid
xychart-beta
    title "beautifulrem/forge-neo-remi 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 578 --> 2199
    line [713, 1050, 1242, 1538, 1876, 2064]
```

2026-11-28 713 → 2026-12-04 2,064（+1,351）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `121ded420696` · [字段定义](../../DATASET.md)*
