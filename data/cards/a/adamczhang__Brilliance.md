# adamczhang/Brilliance

⭐ 64 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 个人维护

**AMD R9700 显卡的 Windows 原生 LLM 推理服务器**

Radiance（C++/HIP LLM 推理引擎）的 Windows 11 原生构建分支，面向 AMD Radeon AI PRO R9700（RDNA4/gfx1201）显卡，无需 WSL/Linux/Docker。以 API 服务器形式提供 OpenAI 风格与 Anthropic 风格接口，任意可设置 base URL 的客户端可接入；附带仪表盘显示模型速度与请求量、Sandbox 聊天测试、YAML 启动配置与推荐模型/量化文件清单。限制：GPU 代码仅针对 gfx1201，TTS 与音乐生成接口返回 501，模型可能占用大量主机内存（部分配置约 80 GiB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 RDNA4（gfx1201）AMD 显卡上运行本地 LLM 推理，免 WSL/Docker
- 同时提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages 接口
- Web 仪表盘含模型加载/卸载、聊天 Sandbox 与速度/请求数统计
- 按显卡数量提供 YAML profile 与推荐模型文件/速度表

## 适用场景

- 在 R9700/9070 显卡的 Windows 机器上本地部署大模型 API 服务
- 为 Open WebUI、OpenCode 等客户端提供本地推理后端
- 按官方速度表选择适合 1/2/4 卡配置的模型文件与启动配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A native Windows 11 build of Radiance, the C++/HIP LLM
> L109: - **Brilliance is an API server.** Start it on a model, then point an app or agent at
> L139: |AMD Radeon AI PRO R9700 (`gfx1201`, 32 GB)|The card it is built for and tested on (Supported models)|

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 18 --> 68
    line [22, 27, 31, 34, 39, 42, 52, 55, 64]
```

2026-12-09 22 → 2026-12-18 64（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a40a6aefa88b` · [字段定义](../../DATASET.md)*
