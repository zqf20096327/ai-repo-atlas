# LJMStark/Colab-Tools

⭐ 62 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/LJMStark/Colab-Tools) · [官网](https://colab.tools/en/) · 个人维护 · 中文 README

**免费桌面端 Google Colab 管理：GPU 排队、自动关机、ComfyUI 部署**

基于官方 google-colab-cli 构建的 Windows/macOS 桌面应用，用 Go 编写。核心功能：一键部署 MiniMax H3/H3 Flash 的 ComfyUI 工作流、按优先级排队 GPU 并自动回退、检测空闲后自动关闭运行时以节省 Compute Units、将渲染片段备份到 Google Drive、通过 SSH 隧道在本地浏览器打开 ComfyUI；另含 LLM Proxy 模式，把 Colab 上的模型接入本地编码工具。运行时操作均调用官方 CLI，凭证加密存储于系统钥匙串。Windows 需 WSL 2 + Ubuntu 24.04。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于官方 google-colab-cli，凭证存于 macOS Keychain / Windows 凭证管理器
- 空闲检测后自动关闭运行时并回查会话列表验证停止
- 一键部署 H3/H3 Flash/GGUF/LLM Proxy 等 7 种任务模板，GPU 优先级排队与回退
- H3 权重经 rsync 复制到本地 NVMe，成品片段直写 Drive outputs/

## 适用场景

- 在 Colab 上批量渲染 H3 视频并自动备份到 Drive
- 夜间防止 GPU 空跑浪费 Compute Units
- 把 Colab 云 GPU 作为本地 AI 编码工具的模型后端

## 场景标签

`模型网关` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Colab Tools is a free, MIT-licensed Google Colab desktop app for Windows 11 x64 (WSL 2 with Ubuntu 24.04) and macO
> L41:  - **How Colab Tools helps**. It uses deployment status, the ComfyUI queue, and available GPU and CPU load signals 
> L114: - **Strictly Official CLI Execution**: Runtime start/stop, quota checks, SSH tunnels (`colab ssh --proxy-mode`), a

## 星数曲线

```mermaid
xychart-beta
    title "LJMStark/Colab-Tools 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-24"]
    y-axis "stars" 0 --> 67
    line [3, 7, 22, 31, 34, 38, 47, 49, 51, 53, 57, 59, 60, 62, 62]
```

2026-11-26 3 → 2026-12-24 62（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `70199d18f80d` · [字段定义](../../DATASET.md)*
