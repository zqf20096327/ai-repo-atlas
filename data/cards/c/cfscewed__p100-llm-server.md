# cfscewed/p100-llm-server

⭐ 7 · Shell · 推送 2026-12-27 · [GitHub](https://github.com/cfscewed/p100-llm-server) · 个人维护

**在两张二手 Tesla P100 上跑两个本地大模型的装机脚本**

面向 Ubuntu 24.04 的一键安装脚本：安装 NVIDIA 驱动与 CUDA、编译针对 P100 调优的 llama.cpp 分支、下载 Qwen 3.8 27B 与 Qwen4 35B-A3B 两个 GGUF 模型，并以 systemd 服务运行 llama-server（131072 上下文、MTP 推测解码、OpenAI 兼容 API），配套 Open WebUI、SearXNG 私有搜索（Docker 运行）与可选仪表盘、风扇控制。llm-switch 命令在两模型间切换。README 附参考硬件清单与故障排查表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个脚本完成驱动、CUDA、llama.cpp P100 分支、模型与服务安装
- llm-switch 一条命令在两个模型间切换，各约 2 分钟加载
- MTP 推测解码提升生成速度，附 mtp-bench.sh 基准与调参
- 双卡 tensor split 加 -ot CPU 卸载使 36 GB 权重跑进 32 GB 显存

## 适用场景

- 用两张二手 P100 组建家庭局域网本地 LLM 服务
- 给 Open WebUI 提供带联网搜索的私有聊天后端
- 在固定硬件上对比不同 draft 数的 MTP 生成速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L83: |3|llama.cpp fork tuned for two P100s, built for `sm_60` at a pinned commit|`~/llama.cpp-p100`|
> L85: |5|`llama-server` service with an API key and MTP, a unit per model, and `llm-switch`|`127.0.0.1:8090`, `/etc/llm-m

## 星数曲线

```mermaid
xychart-beta
    title "cfscewed/p100-llm-server 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2026-12-31 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `24e2dd956813` · [字段定义](../../DATASET.md)*
