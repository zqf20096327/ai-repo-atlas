# vllm-project/vvm

⭐ 14 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/vllm-project/vvm) · 组织维护

**为 vLLM 用户管理多版本隔离环境并即时切换的版本管理器**

vvm 是 vLLM 的版本管理工具：为每个版本创建独立 Python venv（位于 ~/.vvm/versions/），支持按 release、nightly、commit、branch、PR、git URL 或本地仓库安装，通过符号链接与 PATH/VIRTUAL_ENV 更新实现切换。默认从 wheels.vllm.ai 拉取预编译 wheel，无可用 wheel 时提示从源码编译，支持 CUDA 变体选择与自动探测。以单个静态二进制分发，仅需 uv 与 python3。提供 install-extra 命令按 vllm 自身的 pin 安装 DeepGEMM、FlashInfer、DeepEP 等附加包。仅支持 Linux x86_64/aarch64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个版本独立 venv，切换通过符号链接与 PATH 更新完成
- 支持 release/nightly/commit/branch/PR/git URL/本地仓库多种安装源
- 预编译 wheel 优先，编译回退时检测 GPU 架构并复用未变更的内核
- install-extra 按 vllm 的 pin 安装 DeepGEMM/FlashInfer/DeepEP

## 适用场景

- 在同一台机器上并行使用多个 vLLM 版本做测试
- 在分支或 PR 上验证未发布的 vLLM 改动
- 按提交精确复现某次构建所需的 C++/CUDA 组合
- 为本地 vLLM 开发提供可编辑安装与增量编译

## 场景标签

 · 领域:AI 基础设施/版本管理工具

## 证据(README 行号)

> L1: # vvm — vLLM Version Manager
> L17: - **No runtime deps** — single static binary; needs only `uv` and `python3`.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vvm 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `43ecedbe63f6` · [字段定义](../../DATASET.md)*
