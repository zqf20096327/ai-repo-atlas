# jia1217/vigenflow

⭐ 40 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jia1217/vigenflow) · [官网](https://jia1217.github.io/vigenflow/) · 组织维护

**在 AMD Ryzen AI NPU 上本地运行图像/视频扩散模型**

在 AMD Ryzen AI 300 系列 XDNA 2 NPU 上全本地运行扩散模型的推理工具：支持文生图、图像编辑、放大与文/图生视频（部分含声音），提供浏览器 UI 与 OpenAI 兼容 API，无需 Python/Docker（Docker 为可选途径）。内置 10 余个 DiT 模型（FLUX、Qwen Image、Wan2.2 等）的下载与运行，C++ 管线开源并附模板供接入自有模型。硬件限定 Ryzen AI 300 系列，Windows 或 Ubuntu 24.04。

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

- 文生图、图像编辑、放大（×1/×2/×4）、文/图生视频（含声音）四类任务
- 提供 ComfyUI 节点与 OpenAI 兼容 API，可接 Open WebUI
- 开源 C++ 管线与 NPU 内核模板，支持自带 DiT 模型
- 提供 Windows/Ubuntu 安装包及 Docker/Podman 安装脚本

## 适用场景

- 在我的 Ryzen AI 笔记本上离线生成图片
- 本地给照片做放大和编辑修改
- 不用云端 API 在本地生成短视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Create, edit and upscale images, and make short videos, on your own PC with an AMD Ryzen AI NPU.**
> L77: - **Processor:** AMD Ryzen AI 300 series with an XDNA 2 NPU and AVX-512. VigenFlow is tested on the Ryzen AI 9 HX 3
> L219: Our paper explains how VigenFlow works: **VigenFlow: A Full-Stack DiT Framework for Ryzen AI NPUs**. Differences f

## 星数曲线

```mermaid
xychart-beta
    title "jia1217/vigenflow 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-27", "2027-01-02"]
    y-axis "stars" 30 --> 41
    line [31, 32, 35, 38, 39, 40, 40]
```

2026-12-03 31 → 2027-01-02 40（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c444a15348c1` · [字段定义](../../DATASET.md)*
