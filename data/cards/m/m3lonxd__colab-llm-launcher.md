# m3lonxd/colab-llm-launcher

⭐ 4 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/m3lonxd/colab-llm-launcher) · 个人维护

**在 Google Colab GPU 上启动多款开源大模型并暴露兼容 API 的启动脚本**

一组 shell 脚本，通过 google-colab-cli 在 Colab A100/G4/L4 实例上部署 4 个 MoE 开源模型（GLM-5.3-Flash 321B、MiniMax-M3.1 428B、Hy4-Flash 220B、Ling-3.2-air 128B），使用 Project Maya 引擎按 GPU 架构编译并自适应选择量化与上下文长度，推理服务绑定 VM 内回环地址，再经 SSH 隧道映射到本地 18100 端口，以 OpenAI/Anthropic 兼容 API 与 Web UI 供客户端调用。提供配额安全的多 GPU 分配、会话复用与 stop.sh 停止计费。需已认证的 colab CLI 与 ed25519 SSH 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个 MoE 模型的一键启动，支持 EXL3/Maya GGUF 量化与 32K–262K 上下文选项
- 按 VM 的 CUDA compute_cap 编译引擎并依据 VRAM/RAM 动态配置量化与内存放置
- SSH 隧道暴露 OpenAI/Anthropic 兼容 API，兼容 Claude Code 等客户端
- stop.sh 终止隧道与 Colab 会话并确认 0.00/hr 用量

## 适用场景

- 在 Colab 免费租用的 A100 上本地运行超大参数开源模型
- 给支持 OpenAI/Anthropic 兼容接口的客户端提供本地模型端点
- 在模型间切换时管理 Colab 磁盘与计费用量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: `colab-llm-launcher` runs large open-weight Mixture-of-Experts LLMs (**GLM-5.3-Flash Uncensored 321B**, **MiniMax-M
> L35:  - Reads the VM's CUDA `compute_cap` (`sm_80`, `sm_89`, `sm_120`) and builds `mw00/project-maya` targeting that exa
> L39: 4. **Detached Local SSH Tunnel (`tunnel.sh`):** Establishes `127.0.0.1:18100 -> 127.0.0.1:8090` over `colab ssh --p

## 星数曲线

```mermaid
xychart-beta
    title "m3lonxd/colab-llm-launcher 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e1ef8ee0637a` · [字段定义](../../DATASET.md)*
