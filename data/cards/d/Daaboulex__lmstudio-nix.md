# Daaboulex/lmstudio-nix

⭐ 14 · Nix · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Daaboulex/lmstudio-nix) · 个人维护

**把 LM Studio 打包进 NixOS 的 flake：桌面应用与无头推理服务**

第三方 Nix 打包项目，提供四个包：stable/beta 桌面应用、Bionic agent 应用、含 lms CLI 的无头服务端（OpenAI 兼容 API）。附带 NixOS 系统服务模块（systemd 守护进程、lmstudio 用户/组、端口/防火墙/数据目录选项）与 Home Manager 模块。包基于上游未修改的二进制，仅注入库与 GPU 驱动路径；引擎由 LM Studio 自行下载，支持 CUDA/ROCm/Vulkan 运行时。CI 仅验证包构建与服务启动，未加载模型或使用 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Nix flake 提供 lmstudio/lmstudio-beta/lmstudio-bionic/lmstudio-server 四个包
- NixOS 模块将服务端运行为系统守护进程（systemd 服务与独立用户）
- Home Manager 模块按用户安装桌面应用
- 注入 GPU 驱动路径，支持 CUDA/ROCm/Vulkan 引擎下载

## 适用场景

- 在 NixOS 上声明式安装并运行 LM Studio 本地推理
- 多用户机器或服务器上以守护进程方式提供 OpenAI 兼容 API
- 用 Home Manager 为单个用户管理 LM Studio 桌面端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: headless server with its `lms` CLI. It is for running local LLM inference on
> L18: - `lmstudio-server` is the headless `llmster` daemon and the `lms` CLI, for
> L100: LM Studio downloads its own llama.cpp engines. The packages supply the

## 星数曲线

```mermaid
xychart-beta
    title "Daaboulex/lmstudio-nix 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-20", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-04 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d0867fba7348` · [字段定义](../../DATASET.md)*
