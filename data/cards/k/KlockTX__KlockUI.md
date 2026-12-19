# KlockTX/KlockUI

⭐ 31 · JavaScript · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/KlockTX/KlockUI) · [官网](https://github.com/KlockTX/KlockUI/releases/latest) · 个人维护 · 中文 README

**零门槛中文本地文生图 WebUI，包在 ComfyUI 外面**

KlockUI 是包在 ComfyUI 引擎外面的本地 WebUI：选定底模后采样器、调度器、步数、CFG、shift、编码器、VAE 与 LoRA 按架构自动配置，架构靠权重张量名判断。支持中文提示词经本地模型（llama.cpp，CPU 运行，可选）转写为英文后出图，含局部重绘、高清二采、A/B 对比、图库存档与参数配方 JSON 导入导出。针对 8GB 显存/16GB 内存提供分块放大、跳步缓存、低显存启动档等优化并附实测数据。仓库不含推理引擎与模型权重，需按 install.md 安装 ComfyUI 与底模，仅验证过 Windows + NVIDIA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按架构自动配置采样器/步数/CFG/LoRA，架构靠权重张量名判断
- 中文提示词本地转写为英文，llama.cpp CPU 运行不占显存（可选）
- 低显存工程优化：ESRGAN 分块放大、EasyCache 跳步缓存、--lowvram 启动档，附实测数据
- 31 个参数配方可导入导出，LoRA 清单与二采/局部重绘内置

## 适用场景

- 在 8GB 显存单卡上本地跑多个文生图架构
- 用中文描述直接出图而不用记各模型参数
- 把调好的整套生成参数导出 JSON 分享给他人
- 批量出图时自动隔离不匹配的 LoRA

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **零门槛开箱即用的 ComfyUI 本地 WebUI。**
> L18: > **不含推理引擎，也不含任何模型权重。**
> L171: KlockUI 不重写引擎，只在外面包一层——把这些参数**固化成代码里的架构知识**，
> L187: 三个进程都在本机：浏览器只是界面，KlockUI 负责把表单翻译成节点图，ComfyUI 执行，GPU 出图。

## 星数曲线

```mermaid
xychart-beta
    title "KlockTX/KlockUI 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-15", "2026-12-19"]
    y-axis "stars" 17 --> 32
    line [18, 24, 26, 27, 28, 27, 28, 30, 31, 31]
```

2026-11-20 18 → 2026-12-19 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9fec00ef8615` · [字段定义](../../DATASET.md)*
