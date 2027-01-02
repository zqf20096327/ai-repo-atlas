# Crvesoft/CookLLM

⭐ 46 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Crvesoft/CookLLM) · 个人维护 · 中文 README

**Windows 本地大模型桌面启动器：多引擎管理、显存智能预设、一键启停**

基于 Tauri 2（Rust）+ React 19 的 Windows 桌面程序，统一管理 llama.cpp / Basalt / PolyStrata / KVMem / NInfer 等本地推理引擎与 GGUF / BASALT / NINFER 格式模型。核心机制包括：拖拽导入模型后自动读取文件头解析架构与量化等级、按本机显存/内存/CPU 测算生成快速/均衡/质量三档运行预设、Rust 托管引擎子进程实现一键启停与进程树清理、内置 Hugging Face 与魔搭双源模型下载、提供 OpenAI 格式 /v1 接口与内嵌 WebUI。仅提供 Windows 安装包，性能监测依赖 nvidia-smi。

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

- 统一管理 6 类本地推理引擎分支，支持在线安装与更新
- 按显存、内存、CPU 与模型 KV 结构自动生成三档运行预设
- 常驻路由按 Model ID 热切换加载模型与引擎（默认端口 9930）
- 提供 OpenAI 兼容 /v1 接口，可对接任意第三方客户端

## 适用场景

- 在 Windows 电脑上一站式管理本地 GGUF 模型与多个推理引擎
- 不想手动调参，让程序按显存自动生成启动预设
- 从 Hugging Face 或魔搭社区下载模型并自动入库
- 本地起 OpenAI 兼容接口给其他客户端软件调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **轻量本地大模型桌面启动器（支持 llama.cpp / Basalt / PolyStrata / KVMem / NInfer）** —— 面向 GGUF / BASALT / NINFER 模型打造的 Windows 桌
> L243: |**推理底层**|llama.cpp / Ninfer / Ninfer-KVMem / PolyStrata|本地高速运行 GGUF / Ninfer 大模型|

## 星数曲线

```mermaid
xychart-beta
    title "Crvesoft/CookLLM 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 47
    line [29, 32, 33, 34, 35, 36, 38, 39, 40, 42, 44, 46, 46]
```

2026-12-07 29 → 2027-01-02 46（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `98f515e9e1eb` · [字段定义](../../DATASET.md)*
