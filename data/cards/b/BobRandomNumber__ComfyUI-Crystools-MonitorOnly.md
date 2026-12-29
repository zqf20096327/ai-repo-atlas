# BobRandomNumber/ComfyUI-Crystools-MonitorOnly

⭐ 28 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BobRandomNumber/ComfyUI-Crystools-MonitorOnly) · 个人维护

**ComfyUI 界面内的 CPU/GPU/内存实时资源监控插件**

ComfyUI-Crystools 的精简分支，仅保留系统资源监控功能：在 ComfyUI 界面内实时显示 CPU、RAM、GPU、VRAM、HDD 使用情况，移除了原项目的功能节点套件与大部分依赖。NVIDIA 通过 nvidia-ml-py（NVML）读取，AMD/ROCm 后端读取 Linux sysfs 接口且无需额外依赖，按 torch 构建自动选择后端，支持按 PCI 槽位对齐多 GPU 编号。通过 git clone 到 custom_nodes 目录并 pip 安装依赖后使用，设置项支持开关监控项、调整刷新率与显示尺寸。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅保留监控功能的精简分支，去除功能节点与多余依赖
- NVIDIA（NVML/nvidia-ml-py）与 AMD/ROCm（Linux sysfs）双后端，自动按 torch 构建选择
- 混合厂商多 GPU 环境下按 PCI 槽位匹配 torch 设备序号
- 设置面板可开关监控项、调整刷新率与监控条尺寸

## 适用场景

- 在 ComfyUI 中实时查看 GPU/VRAM 占用情况
- AMD ROCm 环境下监控显卡利用率与温度
- 混合 NVIDIA/AMD 多卡机器上确认实际渲染所用显卡

## 场景标签

 · 领域:AI 图像生成工具链/系统监控

## 证据(README 行号)

> L7: This is a, "Monitor Only" version of the Crystools extension for ComfyUI. It provides the real-time system resource 
> L9: The purpose of this fork is to provide the monitoring functionality without the additional node suite, or dependenci
> L42: * **Automatic backend selection:** The active backend follows the installed torch build. ROCm builds (`torch.versio

## 星数曲线

```mermaid
xychart-beta
    title "BobRandomNumber/ComfyUI-Crystools-MonitorOnly 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-26", "2026-12-29"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-30 27 → 2026-12-29 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c5377d43b15b` · [字段定义](../../DATASET.md)*
