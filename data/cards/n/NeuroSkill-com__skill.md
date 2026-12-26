# NeuroSkill-com/skill

⭐ 111 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/NeuroSkill-com/skill) · [官网](https://neuroskill.com) · 组织维护

**面向 BCI 研究者的本地神经反馈与 EXG 分析桌面应用**

用 Rust 编写的本地优先桌面应用，单二进制运行：实时 EXG 流可视化、GPU 频带功率分析、神经嵌入、睡眠分期、UMAP 可视化、标注与相似度检索，并集成本地 LLM 与 TTS、LSL 流与远程手机访问、WebSocket/HTTP API。支持 20 余个厂商的 EEG/生理设备，兼容任意 LSL 数据源，可接入 20 余个 EXG/BCI 基础模型；有 GPU 时用 Metal/CUDA/Vulkan 等后端，无 GPU 回退 CPU。仅限科研用途，非医疗设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Rust 桌面应用，实时 EXG 流与可视化
- GPU 频带功率分析、睡眠分期、UMAP 与相似度检索
- 支持 20 余厂商设备（Muse、Emotiv、OpenBCI 等）及任意 LSL 源
- 接入 20 余个 EXG/BCI 基础模型（LaBraM、Brain-JEPA、SleepFM 等）

## 适用场景

- 科研场景下采集并可视化多设备 EEG 数据
- 对睡眠数据进行分期与 UMAP 降维分析
- 接入 LSL 数据源做本地神经反馈实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: NeuroSkill is a local-first desktop neurofeedback + BCI app written in Rust: one binary, its window drawn with thre
> L28: - GPU band-power analysis + neural embeddings
> L36: Models run on the GPU where there is one: Metal on macOS, CUDA or DirectX 12 on

## 星数曲线

```mermaid
xychart-beta
    title "NeuroSkill-com/skill 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 106 --> 112
    line [107, 108, 109, 110, 111, 111]
```

2026-11-27 107 → 2026-12-26 111（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `625ef3e93085` · [字段定义](../../DATASET.md)*
