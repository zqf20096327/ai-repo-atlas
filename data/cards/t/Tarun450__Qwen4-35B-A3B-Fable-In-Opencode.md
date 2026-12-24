# Tarun450/Qwen4-35B-A3B-Fable-In-Opencode

⭐ 10 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Tarun450/Qwen4-35B-A3B-Fable-In-Opencode) · 个人维护

**在 Kaggle 免费 T4 上用 llama.cpp 跑 Qwen4-35B 并接入 OpenCode 的部署指南**

一组 Kaggle notebook 脚本与配置说明：在双 T4 GPU 上从源码编译 llama-server，加载 Q4_K_M 量化模型并外挂 --ple engram 查找表，通过 Pinggy/SSH 反向隧道暴露 OpenAI 兼容 /v1 端点，再配置 OpenCode Desktop 作为客户端进行带工具调用的代码对话。README 记录了资源占用测算、各启动参数的作用、免费隧道 60 分钟到期需重连、会话结束 /tmp 清空需重建等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama-server 外挂 --ple engram 表，配合 --split-mode layer 在双 T4 分层加载约 22 GB 权重
- --jinja 渲染原生聊天模板并输出 tool_calls，供 OpenCode 工具调用
- Pinggy 隧道生成 HTTPS URL，OpenCode 以 openai-compatible provider 接入
- README 附故障排查表（CMake/CUDA、内存、隧道、超时等条目）

## 适用场景

- 在没有本地 GPU 和 API key 的情况下运行 35B 量化模型写代码
- 将 Kaggle 免费 GPU 作为 OpenCode 的后端模型服务
- 参考双 T4 显存切分与 KV cache 量化的参数配置

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Qwen4-35B-A3B Fable 5 Coding on Kaggle T4 ×2 → OpenCode Desktop
> L5: use it as a normal model inside OpenCode Desktop over an HTTPS tunnel.
> L8: file, and you are chatting with a 35B mixture-of-experts coding model.

## 星数曲线

```mermaid
xychart-beta
    title "Tarun450/Qwen4-35B-A3B-Fable-In-Opencode 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 11
    line [6, 8, 9, 10, 10]
```

2026-12-16 6 → 2026-12-24 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `832a9236c877` · [字段定义](../../DATASET.md)*
