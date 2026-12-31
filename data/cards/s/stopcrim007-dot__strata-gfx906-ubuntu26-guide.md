# stopcrim007-dot/strata-gfx906-ubuntu26-guide

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/stopcrim007-dot/strata-gfx906-ubuntu26-guide) · 个人维护 · 中文 README

**在双 MI50 GPU 上运行 Strata+Qwen 模型的部署手册**

一份经过实测验证的运维手册（runbook）：在 Ubuntu 26.04 上通过 Distrobox 容器隔离 ROCm 6.0.2，从源码为gfx906 架构编译 Strata 推理引擎，并部署 Strata Manager 与 Hermes Agent/Hermes Desktop，接入本地 OpenAI 兼容服务（127.0.0.1:8080/v1）。给出模型分片下载、引擎包装脚本、双 GPU expert 常驻显存方案、启动顺序与健康检查命令，附 63K 上下文下的吞吐、KV 缓存命中率与温度实测数据，并列出端口冲突、包装脚本被覆盖等已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Distrobox 容器隔离 ROCm 6.0.2，绕开 Ubuntu 26.04 官方不支持的限制
- gfx906 标志从源码编译 Strata，24,576 个 MoE 专家中 15,251 个载入 32 GB HBM2
- engine/strata 包装脚本在 --serve 模式注入双 GPU、DFlash2 与 --vision 标志
- 附实测基准：27.1–54.6 t/s 输出，88–94.5% expert 命中率

## 适用场景

- 手头有 MI50/Radeon VII 等旧 Vega 20 显卡想在 Linux 上跑本地大模型
- 需要在 Ubuntu 26.04 上隔离安装 ROCm 并从源码构建推理引擎
- 搭建本地 OpenAI 兼容端点并接入 Hermes Agent 桌面客户端
- 参考 64K 上下文下的双卡显存分配与性能数据做容量规划

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: A complete, production-tested runbook for running **Strata** (`Qwen3.8-Flash-Next IQ3_XXS` + `DFlash2` + `strata-vi
> L26: Official ROCm 6.0.2 requires Ubuntu 22.04, and prebuilt Strata releases (AppImage/installers) do not include `gfx90

## 星数曲线

```mermaid
xychart-beta
    title "stopcrim007-dot/strata-gfx906-ubuntu26-guide 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `04e0f8519e3d` · [字段定义](../../DATASET.md)*
