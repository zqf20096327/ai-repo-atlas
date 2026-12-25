# kama0630-cmyk/ComfyUI-Krea2-Studio-Pack

⭐ 4 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kama0630-cmyk/ComfyUI-Krea2-Studio-Pack) · [官网](https://registry.comfy.org/publishers/kama0630/nodes/krea2-studio-pack) · 个人维护

**为 ComfyUI 提供 Krea 2 多角色参考与角色生成的自定义节点与工作流包**

面向 ComfyUI 用户的 Krea 2（12B DiT + Qwen3-VL-4B）节点与工作流合集，包含三个工作流：多角色参考工作室（最多 4 个角色的面部与服装分离引用槽）、角色工厂（T2I/面部锁定/服装迁移/组合四种模式）、Pro Studio（T2I/I2I/Inpaint 及 SeedVR2 修复管线）。支持 INT8 量化与 BF16/FP16 检查点，11 个模型加载器嵌入 properties.models 可一键下载，也可运行独立 Python 下载脚本。安装依赖 RedNodeStudio、rgthree、Impact Pack 等配套节点包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个工作流：多角色参考、角色工厂、Pro Studio（T2I/I2I/Inpaint）
- 支持 INT8 量化与 BF16/FP16 检查点
- 11 个模型加载器一键自动下载 + 独立下载脚本
- 1-Click LED Cockpit UI 与 4 段预览/精修切换

## 适用场景

- 在 ComfyUI 中生成多个角色且保持面部与服装一致性
- 将参考图的服装迁移到新角色
- 用 SeedVR2 管线将草稿放大到 2K 分辨率

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: All-in-one ComfyUI custom nodes and production-ready workflows for **Krea 2 (12B DiT + Qwen3-VL-4B)**, supporting bo
> L17: 1. **Multi-Character Reference Studio (`workflows/Krea2_MultiChar_Studio_v2.0.json`)**

## 星数曲线

```mermaid
xychart-beta
    title "kama0630-cmyk/ComfyUI-Krea2-Studio-Pack 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fdc34a7cb168` · [字段定义](../../DATASET.md)*
