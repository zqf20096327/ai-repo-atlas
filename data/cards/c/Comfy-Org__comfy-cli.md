# Comfy-Org/comfy-cli

⭐ 1,100 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Comfy-Org/comfy-cli) · [官网](https://docs.comfy.org/comfy-cli/getting-started) · 组织维护

**安装、运行和扩展 ComfyUI 的命令行工具**

comfy-cli 是面向 ComfyUI 的命令行工具，提供一条命令安装并启动 ComfyUI、管理自定义节点（安装/更新/快照/二分排查）、从 CivitAI 与 Hugging Face 下载模型、对本地服务器运行工作流并自动转换 UI 格式 JSON。通过 `comfy generate` 直接调用托管图像/视频模型，支持 `--where cloud` 将工作流路由到 Comfy Cloud（消耗订阅额度）。Python 3.10+ 环境，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装、启动、更新 ComfyUI 与 ComfyUI-Manager
- 通过 uv 实现快速依赖解析，自动处理 GPU 相关的 PyTorch wheel 选择
- 支持将工作流路由到 Comfy Cloud（无需本地 GPU）
- 每个命令输出结构化 --json，附捆绑的 agent 技能

## 适用场景

- 在终端一站式安装和管理 ComfyUI 及其自定义节点
- 编写脚本或 CI 自动化工作流执行与版本回滚
- 无 GPU 机器上通过云端运行生成任务

## 场景标签

 · 领域:AI 图像生成/开发工具

## 证据(README 行号)

> L10: comfy-cli is a command-line tool for installing, running, and extending
> L12: generative-media engine. Set up ComfyUI, install custom nodes and models, run
> L21: - 🚀 One-command ComfyUI install and launch
> L29: - ☁️ Route any workflow to **Comfy Cloud** with `--where cloud` (no GPU required)

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-cli 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1072 --> 1103
    line [1074, 1076, 1077, 1078, 1080, 1082, 1083, 1085, 1086, 1088, 1087, 1089, 1091, 1092, 1093, 1096, 1100, 1101, 1101]
```

2026-12-04 1,074 → 2027-01-02 1,101（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ac9e488ecafc` · [字段定义](../../DATASET.md)*
