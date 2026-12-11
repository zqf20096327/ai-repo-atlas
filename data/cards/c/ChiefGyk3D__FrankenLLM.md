# ChiefGyk3D/FrankenLLM

⭐ 37 · Shell · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ChiefGyk3D/FrankenLLM) · 个人维护

**多 NVIDIA GPU 上按卡部署 Ollama LLM 服务的安装管理脚本集**

针对多 NVIDIA GPU 主机的部署工具：通过交互式安装器或手动脚本，在每个 GPU 上运行独立 Ollama 实例（分离端口与 systemd 服务），实现按 VRAM 选模型、开机自启、模型预热、GPU 健康监测与驱动自动修复，运行看门狗每五分钟检测驱动漂移并通过 Discord/ntfy/Matrix/邮件告警。可选安装 Open WebUI 作为界面，支持本地与 SSH 远程部署，面向 Ubuntu Server 24.04。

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

- 每 GPU 独立 Ollama 实例与隔离模型存储，按 VRAM 优化模型选择
- systemd 服务与开机自动预热模型到显存
- GPU 健康监测：驱动不匹配自动重载模块，最多重启 3 次
- 看门狗每五分钟检查驱动/VRAM/端口并告警

## 适用场景

- 家庭实验室多 GPU 机器上同时跑多个本地模型
- 专用 LLM 服务器无人值守运行与驱动故障自愈
- 在远程服务器上通过 SSH 部署按卡分模型的服务
- 为 Open WebUI 配置 RAG 嵌入模型与知识库数据集

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Run separate LLM models on each of your NVIDIA GPUs simultaneously. Perfect for multi-GPU setups where you want to m
> L17: - 🎯 **Per-GPU Model Serving** - Run different models optimized for each GPU's VRAM
> L70: - ✅ Ollama per-GPU services (with systemd)

## 星数曲线

```mermaid
xychart-beta
    title "ChiefGyk3D/FrankenLLM 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-11"]
    y-axis "stars" 21 --> 38
    line [22, 23, 24, 26, 27, 28, 29, 30, 32, 34, 36, 37, 37]
```

2026-11-12 22 → 2026-12-11 37（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ea65bcb9f900` · [字段定义](../../DATASET.md)*
