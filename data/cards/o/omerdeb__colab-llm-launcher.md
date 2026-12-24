# omerdeb/colab-llm-launcher

⭐ 4 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/omerdeb/colab-llm-launcher) · 个人维护

**Colab 多模型多 GPU LLM 启动脚本：OpenAI 兼容 API + SSH 隧道**

由 Bash 脚本组成的启动器，通过 google-colab-cli 在 Google Colab GPU（A100/G4/L4）上运行 GLM-5.3-Flash、MiniMax-M3.1、Hy4-Flash、Ling-3.2-air 四个开源 MoE 大模型的量化版本。机制：会话复用、GPU 自动分配与配额安全中断、按 VM CUDA 架构编译推理引擎 Project Maya、远端推理服务器绑定回环端口，并通过本地 SSH 隧道以 OpenAI/Anthropic 兼容 API 暴露。需要已认证的 colab CLI 与 ed25519 SSH 密钥。面向想在 Colab 上本地运行超大模型的个人用户。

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

- 运行 4 个 MoE 开源大模型，量化档位随 GPU VRAM/RAM/磁盘动态确定
- SSH 隧道暴露 OpenAI 与 Anthropic 兼容 API，支持 Claude Code 等客户端
- 推理服务器绑定 VM 回环 127.0.0.1:8090，SHA-256 校验安装
- stop.sh 停止会话并确认 Colab 计费归零

## 适用场景

- 在 Colab GPU 上运行 128B–428B 参数的开源模型
- 给本地 OpenAI/Anthropic 兼容客户端接入 Colab 上的模型
- 按需启动/停止 Colab 会话控制算力消耗

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: `colab-llm-launcher` runs large open-weight Mixture-of-Experts LLMs (**GLM-5.3-Flash Uncensored 321B**, **MiniMax-M
> L39: 4. **Detached Local SSH Tunnel (`tunnel.sh`):** Establishes `127.0.0.1:18100 -> 127.0.0.1:8090` over `colab ssh --p

## 星数曲线

```mermaid
xychart-beta
    title "omerdeb/colab-llm-launcher 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0920175bca83` · [字段定义](../../DATASET.md)*
