# lingfish/ollama-deb

⭐ 24 · HTML · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/lingfish/ollama-deb) · [官网](https://lingfish.github.io/ollama-deb/) · 个人维护

**为 Debian 提供 ollama .deb 包与 APT 仓库的打包项目**

非官方的 ollama Debian APT 仓库：从上游 ollama 每个 release tag 自动构建原生 .deb 包，支持 amd64 与 arm64，可用 `apt install ollama` 安装。安装后自动启用 systemd 或 init.d 服务并以专用系统用户运行，支持 apt 升级与清除；GPU 后端（NVIDIA CUDA、AMD ROCm、Vulkan）拆分为可选包按需安装，CPU 推理开箱即用。可通过 extrepo 或手动添加仓库源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- apt install ollama 一条命令安装，支持 apt upgrade 升级与 purge 清除
- 安装后自动配置并启动 systemd/init.d 服务，以专用 ollama 用户运行
- NVIDIA CUDA / AMD ROCm / Vulkan GPU 后端为可选独立包
- 从上游每个 release tag 由 GitHub workflow 自动构建

## 适用场景

- 在 Debian 及其衍生发行版上用包管理器安装和维护 ollama
- 希望 ollama 随系统统一升级并作为服务常驻运行
- 按 GPU 硬件类型选择性安装 CUDA/ROCm/Vulkan 后端

## 场景标签

 · 领域:操作系统/软件分发

## 证据(README 行号)

> L1: # ollama-deb: ollama .deb packages and APT repository for Debian
> L6: `apt install ollama`. This is an unofficial APT repository of native `.deb` packages, built automatically by a GitHu
> L32: - **GPU backends as optional packages**, so you only install what your hardware needs

## 星数曲线

```mermaid
xychart-beta
    title "lingfish/ollama-deb 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-25 22 → 2026-12-24 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f530d39a61a6` · [字段定义](../../DATASET.md)*
