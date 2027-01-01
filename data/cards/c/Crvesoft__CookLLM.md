# Crvesoft/CookLLM

⭐ 46 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Crvesoft/CookLLM) · 个人维护 · 中文 README

**给本地 LLM 用户的 Windows 桌面启动器，统一管理多引擎与显存预设**

基于 Tauri 2（Rust + React）的 Windows 桌面程序，用于管理和启动本地大模型推理引擎：统一管理 llama.cpp、Basalt、PolyStrata、KVMem、NInfer 等 6 类引擎分支，扫描解析 GGUF/NINFER/BASALT 模型元数据，按本机显存与模型 KV 结构自动生成三档运行预设，提供一键启停、进程树清理、实时日志、性能监测、Hugging Face 与魔搭双源模型下载、GGUF 转容器格式转换，并通过内置 WebUI 与 OpenAI 兼容 /v1 接口对外服务。限制：仅支持 Windows 10/11 x64，开发编译需 Node.js 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎统一管理：llama.cpp / Basalt / PolyStrata / KVMem / NInfer 六类分支
- 按显存与模型 KV 结构自动生成快速/均衡/质量三档预设
- Hugging Face 与魔搭双源模型搜索下载，自动入库
- 提供 OpenAI 兼容 /v1 接口与内置 WebUI 对话

## 适用场景

- 在 Windows 上统一管理多个本地推理引擎和 GGUF 模型
- 按本机显存自动生成启动预设，避免爆显存
- 从 Hugging Face 或魔搭下载模型并自动入库
- 把本地模型通过 /v1 接口对接其他客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **轻量本地大模型桌面启动器（支持 llama.cpp / Basalt / PolyStrata / KVMem / NInfer）** —— 面向 GGUF / BASALT / NINFER 模型打造的 Windows 桌
> L188: 统一管理 6 类本地推理引擎分支，引擎与运行预设可自由组合，启动时自动匹配对应引擎与环境：
> L241: |**推理底层**|llama.cpp / Ninfer / Ninfer-KVMem / PolyStrata|本地高速运行 GGUF / Ninfer 大模型|

## 星数曲线

```mermaid
xychart-beta
    title "Crvesoft/CookLLM 星数(近 13 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 47
    line [29, 32, 33, 34, 35, 36, 38, 39, 40, 42, 44, 46, 46]
```

2026-12-07 29 → 2027-01-01 46（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f0c8bde2d004` · [字段定义](../../DATASET.md)*
