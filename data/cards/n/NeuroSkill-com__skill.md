# NeuroSkill-com/skill

⭐ 112 · Rust · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/NeuroSkill-com/skill) · [官网](https://neuroskill.com) · 个人维护

**本地运行的脑电/BCI 研究桌面应用：采集、可视化与建模**

以 Rust 编写的 local-first 桌面 EXG/BCI 研究工具，单一二进制内置图形界面与后台守护进程（设备管理、录制、模型）。功能包括实时 EXG 流与可视化、GPU 频带功率分析与神经嵌入、睡眠分期、UMAP 可视化、标签与相似度搜索、本地 LLM 与 TTS 集成、LSL 流及手机远程访问，并提供 WebSocket/HTTP API。声明仅供研究使用，非医疗器械，未获 FDA/CE 认证。支持 20 余厂商设备与多个 EXG 基础模型。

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

- 支持 ANT Neuro、Emotiv、OpenBCI、Muse 等 20+ 厂商的 EEG/可穿戴设备，及任意 LSL 数据源
- 收录 ZUNA、LaBraM、EEGPT、Brain-JEPA 等 28 个 EXG/BCI 基础模型目录
- GPU 推理自适应 Metal/CUDA/DirectX 12/Vulkan，无 GPU 时回退 CPU
- 提供 WebSocket/HTTP API 与 iroh 单次配对码的手机远程访问

## 适用场景

- 连接 EEG 头环/放大器进行实时神经反馈实验
- 对 EEG 会话做睡眠分期与 UMAP 可视化分析
- 加载 EXG 基础模型做离线信号编码与嵌入检索
- 通过 LSL 接入外部采集软件的数据流

## 场景标签

 · 领域:神经科学/BCI 研究工具

## 证据(README 行号)

> L12: NeuroSkill is a local-first desktop neurofeedback + BCI app written in Rust: one binary, its window drawn with thre
> L27: - Real-time EXG streaming and visualization
> L36: Models run on the GPU where there is one: Metal on macOS, CUDA or DirectX 12 on

## 星数曲线

```mermaid
xychart-beta
    title "NeuroSkill-com/skill 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 106 --> 113
    line [107, 108, 109, 110, 111, 112, 112]
```

2026-12-03 107 → 2027-01-01 112（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4f73b25905fd` · [字段定义](../../DATASET.md)*
