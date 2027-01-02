# Cedriceuh/freetoken-rdna3

⭐ 30 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Cedriceuh/freetoken-rdna3) · 个人维护

**在 AMD RX 7900 消费级显卡上运行大型 MoE 模型的本地推理服务器**

FreeToken MoE 引擎面向 RDNA3（ROCm）的定制构建：在单卡或双卡 RX 7900 XTX/XT 上运行 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Mistral 5 Nano 等 MoE 模型。机制上专家权重驻留系统内存、GPU 保留常用专家，提供 OpenAI/Anthropic 兼容 API、262k 上下文（可到 1M）、最多 4 个并发请求、工具调用与图像输入。安装依赖 Docker 构建镜像，git clone 后经脚本下载模型并启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重驻留系统内存、GPU 保留高频专家的 MoE 加载方式
- OpenAI/Anthropic 兼容 API，支持 Claude Code、OpenCode 等客户端
- 双卡最多 4 个并发请求，每请求 262k 上下文，可配置至 1M
- serve.sh --check 自动检测机器并给出可运行的模型/配置

## 适用场景

- 在自己的 AMD 显卡上给编码 Agent（OpenCode、Claude Code）提供本地模型后端
- 本地运行 95B-125B 级 MoE 模型处理超长上下文文档
- 为多并发 Agent 会话搭建局域网推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run big Mixture-of-Experts models on your own PC with one or two AMD Radeon RX 7900 XTX / XT cards.** You get a lo
> L10: It is a tuned build of the FreeToken MoE engine for RDNA3 (ROCm). These
> L93: |System|Linux x86_64 with the in-kernel `amdgpu` driver, and Docker. ROCm, PyTorch and the rest come inside the ima

## 星数曲线

```mermaid
xychart-beta
    title "Cedriceuh/freetoken-rdna3 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2027-01-02"]
    y-axis "stars" 16 --> 30
    line [17, 18, 20, 21, 23, 24, 26, 27, 28, 29, 29]
```

2026-12-04 17 → 2027-01-02 29（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9d1ef8e70316` · [字段定义](../../DATASET.md)*
