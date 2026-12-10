# hometrix/SplashMonitor

⭐ 35 · Swift · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hometrix/SplashMonitor) · 个人维护

**监控 Inco AI Splash 本地推理引擎的 macOS 原生桌面应用**

面向 Apple Silicon Mac 用户的 Splash 推理引擎图形监控套件：此前 Splash 只能通过命令行操作，本应用提供菜单栏与桌面窗口形态，覆盖实时指标仪表盘（prefill/decode tok/s、KV Cache 命中率、TTFT/ITL 延迟、Metal 统一内存占用）、Hugging Face 模型一键下载与热切换、服务器启停与 CLI 参数配置、多轮流式聊天 Playground、已连接客户端检测及 Claude Code/Codex 等代码 Agent 启动器。前置条件是需先用 Homebrew 安装 Inco AI 的 Splash 引擎（M3+、macOS 26.4+、36GB 内存）。提供 brew cask、脚本安装与 DMG 三种安装途径，双语界面，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时仪表盘：prefill/decode tok/s、KV Cache 命中率、TTFT/ITL、Metal 内存监控与内存压力告警
- Hugging Face 模型目录浏览、下载遥测与模型热切换（含 GGUF 变体与 NVIDIA NVFP4/FP8 量化）
- 内置多轮流式聊天 Playground，支持 <think> 折叠与 Markdown 渲染
- 检测已连接客户端（Claude Desktop/Cursor/VS Code 等）并提供 OpenAI 兼容 endpoint 的接入指南

## 适用场景

- 在菜单栏实时查看 Splash 本地推理的 token 速度与内存占用
- 图形化管理本地模型下载、切换与服务器启停
- 给 Claude Desktop、Cursor 等 IDE 客户端配置本地推理网关
- 对本地模型做冒烟测试与速度基准诊断

## 场景标签

 · 领域:AI 基础设施/推理监控工具

## 证据(README 行号)

> L29: Hasta ahora, Splash solo podía operarse desde la línea de comandos. **Splash Monitor** transforma esa experiencia e
> L131: Splash Monitor es un monitor gráfico para el motor de inferencia local **Splash** de Inco AI. Antes de instalar Sp
> L45: #### 📊 Dashboard de Métricas en Tiempo Real

## 星数曲线

```mermaid
xychart-beta
    title "hometrix/SplashMonitor 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 33, 34, 35, 35]
```

2026-11-11 30 → 2026-12-10 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e3bab18c3389` · [字段定义](../../DATASET.md)*
