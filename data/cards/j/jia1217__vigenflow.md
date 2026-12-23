# jia1217/vigenflow

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jia1217/vigenflow) · 个人维护

**在 AMD Ryzen AI NPU 上本地运行图像/视频扩散模型的工具**

VigenFlow 在 AMD Ryzen AI 300 系列 NPU 上本地运行扩散模型，提供文生图、图像编辑、超分辨率放大及文/图生视频（含声音）功能，附带浏览器 UI 与 OpenAI 兼容 API，无需 Python 或 Docker（亦有 Docker/Podman 部署路径）。权重以 BFP16 预转换格式提供，部分模型（MiniMax-H3）在本地转换。支持 Windows x64 与 Ubuntu 24.04，提供 ComfyUI 节点与 OpenWebUI 接入方式。部分模型权重限制商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图、图像编辑、×1/×2/×4 超分与文/图生视频（含声音）
- 模型权重预转换为 NPU 所用的 BFP16 块格式
- 浏览器 UI 与 OpenAI 兼容 API，文件保留本地
- 提供 ComfyUI 节点与 OpenWebUI 可选接入

## 适用场景

- 在没有独显的 Ryzen AI 笔记本上本地生成图像和短视频
- 对已有照片做本地编辑和超分辨率放大
- 通过 ComfyUI 工作流调用本地 NPU 生成能力
- 本地化处理图片视频，文件不上传云端

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Create, edit and upscale images, and make short videos, on your own PC with an AMD Ryzen AI NPU.**
> L5: ⚡ **Up to 4x faster than the built-in GPU.** Browser UI included, no Python or Docker, and your files stay on your P
> L93: - **Processor:** AMD Ryzen AI 300 series with an XDNA 2 NPU and AVX-512. VigenFlow is tested on the Ryzen AI 9 HX 3

## 星数曲线

```mermaid
xychart-beta
    title "jia1217/vigenflow 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 35, 38, 39, 39]
```

2026-11-24 29 → 2026-12-23 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `01467dc17150` · [字段定义](../../DATASET.md)*
