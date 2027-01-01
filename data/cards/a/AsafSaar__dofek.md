# AsafSaar/dofek

⭐ 18 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AsafSaar/dofek) · [官网](https://dofek.dev) · 个人维护

**面向本地运行 LLM 开发者的 Windows/Linux/macOS 系统监视器**

同一代码库提供 TUI 与 Tauri GUI 两种界面的系统监视器，展示 CPU/GPU/VRAM/内存/网络/温度指标，支持蜡烛图与面积图、多 GPU 指标、进程搜索与批量结束、快照导出与 TOML 配置。针对本地运行 LLM 的场景提供 AI 进程分类徽章（推理/加载/空闲）与 VRAM 每进程统计，另附 ollama/docker/net-ping 插件。Windows/Linux/macOS 提供预编译安装包，macOS 仅支持 Apple Silicon，二进制未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 与 Tauri GUI 双界面，单一二进制无运行时依赖
- AI 工作负载检测：每进程 VRAM 与推理/加载/空闲徽章
- 多 GPU 每设备指标，NVML 读取 NVIDIA GPU 数据
- TOML 配置、快照导出与 ollama/docker 等插件

## 适用场景

- 本地运行 ollama 时监控模型加载与 VRAM 占用
- 开发训练任务时按 CPU/GPU 波动排查负载
- 按 AI/DEV/WATCH 分类管理并批量结束进程

## 场景标签

 · 领域:系统监控/开发工具

## 证据(README 行号)

> L3: **GUI and Terminal-native, AI-aware system monitor for Windows, Linux, and macOS.**
> L103: - **AI workload detection** — VRAM per-process, inference/loading/idle badges, auto-classification
> L22: Most system monitors were designed before LLMs ran locally. They treat GPU as an afterthought and VRAM as a footnot

## 星数曲线

```mermaid
xychart-beta
    title "AsafSaar/dofek 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-02 17 → 2027-01-01 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b6ff169aac4c` · [字段定义](../../DATASET.md)*
