# adamczhang/Brilliance

⭐ 137 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 个人维护

**AMD Radeon GPU（RDNA4/R9700）的 Windows 本地 LLM 推理服务器**

面向 Windows 11 x64 + AMD Radeon GPU 的本地 LLM 推理软件，提供 Full（桌面聊天、BetterBench 基准、模型转换）与 Server（API 主机、Fleet Web 仪表盘、Windows 服务）两个版本，围绕 .rad 容器格式运行模型，推理留在本地硬件。内置 Radiance 与 KTQ 两个推理提供者，按 GPU 配置文件自动选择；支持专家卸载与动态专家缓存。安装以 ZIP 分发，需校验 SHA256，不支持从 Brilliance 2 原地升级。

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

- Full/Server 双版本：桌面聊天与网络 API/Windows 服务
- 围绕 .rad 容器格式，支持 32 张模型配置文件（单卡到四卡）
- Radiance 2.14.0 与 KTQ r0.7.17 双推理引擎，按配置自动选择
- 专家卸载与动态专家缓存独立控制

## 适用场景

- 在没有 NVIDIA GPU 的 Windows 机器上本地运行大模型
- 为局域网内其他机器提供 LLM API 服务
- 用桌面端加载本地 .rad 模型文件进行离线对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Run AI models on Windows 11 x64 with AMD Radeon GPUs. Chat in **Desktop**, connect an
> L17: API client, or run a **Server** for other machines on your network. Inference stays on
> L62: - **Radiance 2.14.0 and KTQ r0.7.17** are the two inference providers.

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 22 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 148
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97, 104, 112, 118, 120, 130, 135, 137]
```

2026-12-09 22 → 2027-01-01 137（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2c6a635178b4` · [字段定义](../../DATASET.md)*
