# openvaffel/openvaffel

⭐ 20 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/openvaffel/openvaffel) · [官网](https://OpenVaffel.com) · 个人维护

**让本地大模型把一句话描述变成 macOS/Windows 桌面应用**

一个从源码构建的桌面工具：用户用自然语言描述应用，选择模型（Claude、OpenRouter/Hugging Face/Together/Groq/Fireworks 等云端通道，或 Ollama/LM Studio/vLLM 本地模型）逐步生成代码，在模拟桌面中检验后保存为带独立窗口、图标与版本历史（保留 20 版）的真实应用。内置消费限额（默认 $50/月、$10/应用）与三级权限模型（离线页面→按需申请权限→完全访问），支持 .vaffel 文件分享与命令行操作。尚无预编译下载，需 Rust 环境自行构建；Windows 处于 preview 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 描述→模型分步生成→模拟桌面检验→Save as App 的构建流程
- 自带 Claude、多家云服务商与 Ollama/LM Studio/vLLM 本地模型接入
- 三级权限模型与按版本授权，分享的应用无完全访问权限
- 20 个版本历史，修改不触碰应用已存数据

## 适用场景

- 用一句话生成录屏、抽认卡等日常小工具并安装为桌面应用
- 用本地模型离线生成应用、不产生 API 费用
- 通过对话迭代修改应用并回退到任意历史版本
- 以 .vaffel 文件分享应用源码供他人审阅后安装

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: **Describe an app. Your model builds it, and it installs as a real app on your Mac or Windows PC.**
> L115:  describe ──► the builder (a model, in steps) ──► a draft folder ──► Save as App
> L121: Every app is the same small window program, the Runner, showing its own folder.

## 星数曲线

```mermaid
xychart-beta
    title "openvaffel/openvaffel 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15 --> 21
    line [16, 17, 19, 20, 20]
```

2026-12-04 16 → 2026-12-11 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b0f355ab741b` · [字段定义](../../DATASET.md)*
