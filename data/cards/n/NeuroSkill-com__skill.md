# NeuroSkill-com/skill

⭐ 111 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/NeuroSkill-com/skill) · [官网](https://neuroskill.com) · 组织维护

**本地优先的 BCI/神经反馈桌面应用：接入 EEG 设备做实时分析**

基于 Tauri v2（Rust）与 SvelteKit 构建的本地优先桌面应用，面向脑机接口与神经反馈研究：提供实时 EXG 流可视化、GPU 带功率分析与神经嵌入、睡眠分期、UMAP 可视化、标签与相似度检索，并集成本地 LLM 与 TTS。支持 20+ 品牌 EEG/生理设备与任意 LSL 数据源，内置约 28 个 EXG/BCI 基础模型目录。声明仅限研究用途，非 FDA/CE 认证医疗设备；许可证为 GPL-3.0-only。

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

- 支持 20+ 品牌 EEG/生理设备（Emotiv、Muse、OpenBCI、CGX 等）及任意 LSL 数据源
- 目录内置约 28 个 EXG/BCI 基础模型（LaBraM、EEGPT、Brain-JEPA、SleepFM 等）
- 本地 LLM + TTS 集成，并支持睡眠分期与 UMAP 可视化
- 通过 iroh 实现手机远程访问，配对使用一次性码

## 适用场景

- 接入 EEG 头环或放大器做实时神经数据流可视化与带功率分析
- 对睡眠记录进行分期标注与 UMAP 降维可视化
- 用本地 LLM/TTS 与自己的神经数据交互
- 通过手机远程查看正在运行的采集会话

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: NeuroSkill is a local-first desktop neurofeedback + BCI app built with **Tauri v2 (Rust)** and **SvelteKit**.
> L66: ## Supported EXG/BCI foundation models

## 星数曲线

```mermaid
xychart-beta
    title "NeuroSkill-com/skill 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 106 --> 112
    line [107, 108, 109, 110, 111, 111]
```

2026-11-24 107 → 2026-12-23 111（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f438d87ec560` · [字段定义](../../DATASET.md)*
