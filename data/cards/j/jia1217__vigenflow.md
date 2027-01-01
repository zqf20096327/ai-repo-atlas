# jia1217/vigenflow

⭐ 40 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jia1217/vigenflow) · [官网](https://jia1217.github.io/vigenflow/) · 个人维护

**在 AMD Ryzen AI NPU 上本地运行图像/视频扩散模型**

VigenFlow 是一个本地推理程序：在 AMD Ryzen AI 300 系列的 XDNA 2 NPU 上运行文本生图、图像编辑、放大与文/图生视频（含声音）模型，内置浏览器 UI，无需 Python 或 Docker，文件保留在本地 PC。提供 Windows 与 Ubuntu 安装包及 Docker/Podman 镜像，通过 prepare 脚本下载预转换的 BFP16 权重，列出各模型权重体积、步数与耗时；Ubuntu 视频模型需 ffmpeg，MiniMax-H3 在本机转换约 93 GB 官方权重。部分模型许可限制商用。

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

- 支持 9 个文生图、7 个编辑/放大、3 个视频模型的 NPU 推理
- 内置浏览器 UI 与 API，无需 Python 或 Docker
- 提供模型权重体积、步数与耗时对照表及性能测量说明
- 提供 Windows/Ubuntu 安装包与 Docker/Podman 一键安装脚本

## 适用场景

- 在没有联网云服务的本地 PC 上生成和编辑图像
- 本地生成带声音的短视频
- 将照片放大至最高 4096 像素

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Create, edit and upscale images, and make short videos, on your own PC with an AMD Ryzen AI NPU.**
> L99: - **Processor:** AMD Ryzen AI 300 series with an XDNA 2 NPU and AVX-512. VigenFlow is tested on the Ryzen AI 9 HX 3

## 星数曲线

```mermaid
xychart-beta
    title "jia1217/vigenflow 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-27", "2027-01-01"]
    y-axis "stars" 30 --> 41
    line [31, 32, 35, 38, 39, 40, 40]
```

2026-12-02 31 → 2027-01-01 40（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `023b960d5045` · [字段定义](../../DATASET.md)*
