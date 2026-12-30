# betweentwomidnights/gary-localhost-installer

⭐ 13 · Python · 推送 2026-12-29 · [GitHub](https://github.com/betweentwomidnights/gary-localhost-installer) · [官网](https://thecollabagepatch.com) · 个人维护

**本地运行 9 个音乐生成模型的桌面控制中心**

gary4local 是 gary4juce 的一键安装与控制中心，用 Tauri/Rust/Svelte 构建，管理在本地电脑上以原生 GGML 运行时（audiocraft.cpp、sa3.cpp、acestep.cpp 等）运行的 9 个音乐生成服务，如 MusicGen、MelodyFlow、ACE-Step、Stable Audio、YuE2、magenta realtime 等，各服务暴露在 localhost 端口。功能覆盖模型下载（含哈希校验）、运行时更新、运行时存储位置选择、LoRA 训练入口、应用内自动更新器。支持 Windows/macOS（Apple Silicon）/Linux，也可配合 gary4juce 在 DAW 内运行模型。Windows 安装包与 Linux 包未经操作系统厂商代码签名，macOS 应用已签名公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 9 个本地音乐模型服务，各自以原生 GGML 运行时跑在 localhost 端口
- 模型下载带哈希校验，原生路径无需安装 Python
- 内置 ace-train 与 sa3-train 本地 LoRA 训练
- 支持 CUDA/Vulkan 后端选择与应用内自动更新器

## 适用场景

- 在 Windows 上一键安装并管理本地音乐生成模型服务
- 配合 gary4juce 在 DAW 中调用本地音乐模型
- 在本地为 ACE-Step 或 Stable Audio 训练 LoRA 适配器
- 通过独立应用直接生成音乐而不进入 DAW

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: this is a control center for running 9 music models directly on your
> L69: every service runs on a native GGML runtime built in its own repo.
> L73: - `gary` / MusicGen: `http://localhost:8000` via audiocraft.cpp, a port of Meta's audiocraft

## 星数曲线

```mermaid
xychart-beta
    title "betweentwomidnights/gary-localhost-installer 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `31bbeb2cc3ee` · [字段定义](../../DATASET.md)*
