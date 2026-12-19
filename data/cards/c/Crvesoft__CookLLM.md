# Crvesoft/CookLLM

⭐ 36 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Crvesoft/CookLLM) · 个人维护 · 中文 README

**本地大模型桌面启动器：统一管理多引擎与模型**

基于 Tauri 2（Rust）的 Windows 桌面程序，用于管理本地推理引擎与模型：支持 llama.cpp、Basalt、PolyStrata、KVMem、NInfer 等引擎分支，托管 llama-server 等子进程的启停与进程树清理；按本机显存/内存自动测算并生成三档运行预设；提供模型仓库、Hugging Face 与魔搭双源下载、实时日志、性能监测、推理指标统计、内置对话 WebUI 及 OpenAI 格式 /v1 接口。面向在 Windows 本地运行 GGUF/NINFER 模型的用户，需自备引擎可执行程序与模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理 llama.cpp / Basalt / PolyStrata / KVMem / NInfer 六类引擎分支
- 按显存、内存与模型结构自动生成快速/均衡/质量三档启动预设
- Hugging Face 与魔搭双源模型搜索、榜单与断点续传下载
- 内置 WebUI 与 OpenAI 兼容 /v1 接口，可对接第三方客户端

## 适用场景

- 在一台机器上集中管理多个本地推理引擎和 GGUF/NINFER 模型
- 按本机显存自动生成启动参数，避免手动调参爆显存
- 从魔搭或 Hugging Face 搜索并下载模型后自动入库
- 通过本地 /v1 接口把本地模型接入其他客户端软件

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: > **轻量本地大模型桌面启动器（支持 llama.cpp / Basalt / PolyStrata / KVMem / NInfer）** —— 面向 GGUF / BASALT / NINFER 模型打造的 Windows 桌
> L128: - 使用 Rust 托管 `llama-server` / Ninfer / PolyStrata 子进程，自动检测进程 PID 和端口状态，顶部按钮一键开启关闭
> L182: 统一管理 6 类本地推理引擎分支，引擎与运行预设可自由组合，启动时自动匹配对应引擎与环境：

## 星数曲线

```mermaid
xychart-beta
    title "Crvesoft/CookLLM 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 37
    line [29, 32, 33, 34, 35, 36, 36]
```

2026-12-07 29 → 2026-12-19 36（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ab450eae9fa3` · [字段定义](../../DATASET.md)*
