# adamczhang/Brilliance

⭐ 82 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**面向 AMD RDNA4 显卡的 Windows 本地 LLM 推理服务器**

Radiance（C++/HIP LLM 推理引擎）的 Windows 11 原生构建，目标硬件为 AMD Radeon AI PRO R9700（RDNA4/gfx1201）并扩展支持 RX 9070/9060 系列与 RX 7900。不依赖 WSL、Linux 或 Docker，以 Windows ZIP 分发，附带 Desktop 图形界面与 PowerShell 启动脚本。提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages API，任何可设置 base URL 的客户端均可接入。通过 .rad 容器与配置文件（profiles）管理模型加载、显存/内存预算与多卡并行，插件需按 Brilliance SDK ABI 2 重新编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 风格 API，兼容可设 base URL 的客户端
- 支持 R9700/RX 9060/9070 等 RDNA4 显卡的多卡 profile（TP2/TP4）
- 读取 .rad 容器并自动匹配兼容补丁与插件
- Desktop 界面管理本地模型下载、Fleet 多模型加载与内存预算

## 适用场景

- 在无 WSL/Docker 的 Windows 11 上运行本地 LLM 推理服务
- 为支持自定义 base URL 的客户端提供本地 API 后端
- 在多张 R9700 上运行 DeepSeek/Qwen 等大模型 profile

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A native Windows 11 build of Radiance, the C++/HIP LLM
> L8: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L75: **Brilliance Runtime** is the only runtime on Windows. It powers Desktop, the API server,

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 12 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 16 --> 88
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82]
```

2026-12-09 22 → 2026-12-21 82（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cbb369f574ee` · [字段定义](../../DATASET.md)*
