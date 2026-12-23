# sognix/strata-supervisor

⭐ 6 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sognix/strata-supervisor) · [官网](https://github.com/sognix/unraid-templates) · 个人维护

**为 Strata 本地 LLM 服务器提供 Web UI，手动管理多个模型配置的加载卸载**

基于官方 Strata 镜像构建的第三方 Web UI，用于管理面向消费级 GPU 的大型混合专家模型（Qwen 等）：保留多个 TOML 模型配置，在浏览器中手动加载/卸载，切换模型无需重启容器。支持按角色分配多 GPU（main/helper/off）、按模型的 RAM 模式与内存预算、模型目录浏览与自有 GGUF 文件夹接入。单端口同时提供 UI 与转发到 Strata 的 /v1 API；Web UI 无登录，仅建议在可信网络使用。提供 Unraid 模板与 NVIDIA/AMD 多种镜像标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型配置（每配置一个 TOML 文件），浏览器内手动加载/卸载，切换无需重启容器
- 多 GPU 角色分配（main/helper/off）与每模型 RAM 模式（全专家入 RAM/RAM 预算等）
- 单端口同时提供 Web UI 与 /v1 API 转发，可选独立 API 端口
- 提供 NVIDIA（cuda12/cuda13）与 AMD（多 ROCM 变体）镜像及 Unraid 模板

## 适用场景

- 在 Unraid 或其他 Docker 主机上通过浏览器管理 Strata 的模型加载与切换
- 同一模型保存多套配置（如不同上下文长度）按需手动加载
- 多卡环境下按角色分配 GPU 并控制专家权重在 RAM/显存间的分布

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A web UI for Strata, the local LLM server for large
> L8: Strata's own Docker image loads one model, fixed by environment variables, at container start. This
> L10: load or unload them by hand in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "sognix/strata-supervisor 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-04 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `47368fc05e64` · [字段定义](../../DATASET.md)*
