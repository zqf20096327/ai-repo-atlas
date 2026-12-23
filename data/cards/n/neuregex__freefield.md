# neuregex/freefield

⭐ 2,364 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/neuregex/freefield) · [官网](https://youtu.be/N7mv2v3Txeo) · 组织维护

**开源复刻 Higgsfield 的 ComfyUI 创作工作室：图像/视频/VFX/音频 120 个应用**

在 ComfyUI 与 Comfy SDK 之上重建 Higgsfield 风格的图像、视频、VFX、音频创作应用，共 120 个，每个应用是 apps/ 目录下一个含 app.json 清单与 ComfyUI 工作流的文件夹，Web UI、runner、模型下载与 VRAM 映射均由清单派生。所有模型为开放权重文件，无 API 或伙伴节点；运行后端可选 Modal、按小时租用的 RunPod/Vast.ai GPU，或本机 Docker 一行命令启动，每个应用附带实验室 GPU 实测的耗时与峰值显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120 个应用（119 ready、1 draft），每个为 app.json 清单 + ComfyUI 工作流的文件夹
- 全部开放权重模型，app.json 列出 Hugging Face 仓库、大小与许可证
- 支持 RunPod/Vast.ai 一键模板、Modal 或本机一行命令（start.ps1/start.sh）运行
- Web UI 中每个示例均为真实 GPU 运行，附耗时与峰值 VRAM

## 适用场景

- 在自己的 24 GB NVIDIA 显卡上一行命令跑起图像/视频生成工作室
- 用租用 GPU 模板免安装体验 64 个默认应用
- 从任意 ComfyUI 工作流导入并新增一个应用

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: Image, video, VFX and audio apps in a studio laid out like Higgsfield's, each one a ComfyUI workflow on open weights
> L21: Freefield rebuilds Higgsfield's creative apps (image, video, VFX, audio) on top of ComfyUI and the Comfy SDK.
> L109: |Apps|120: 119 *ready* (39 apps with a workflow of their own, the 5 IC-LoRA apps (`genjutsu`, `reframe`, `sdr-hdr`

## 星数曲线

```mermaid
xychart-beta
    title "neuregex/freefield 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1627 --> 2431
    line [1694, 1723, 1757, 1775, 1789, 1801, 1826, 1857, 1879, 1903, 1962, 1998, 2017, 2043, 2088, 2100, 2113, 2128, 2139, 2160, 2196, 2237, 2254, 2272, 2280, 2321, 2364]
```

2026-11-24 1,694 → 2026-12-23 2,364（+670）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2fe837525947` · [字段定义](../../DATASET.md)*
