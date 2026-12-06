# alphastorm/omp-ninfer

⭐ 52 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alphastorm/omp-ninfer) · [官网](https://alphastorm.github.io/omp-ninfer/) · 个人维护

**在单张 RTX GPU 上为 Oh My Pi 编码代理提供可断点续跑的本地推理**

将 Oh My Pi 编码代理客户端与 NInfer 推理引擎、Qwen3.8 27B 模型绑定为一个经核验的发布层：通过 OpenAI Responses 的 previous_response_id 维护会话延续状态，检查点落盘后可在服务重启后恢复会话；无检查点时回放转录文本，GPU 不可达时回合失败而非回退云端模型。提供三条硬件路线（RTX 5090 走 Docker/WSL2，4090/3090 走 Windows 原生包），附验收检查、基准测试凭据与发布完整性校验脚本。仅支持 Windows 11 客户端与指定 GPU 型号。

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

- 基于 previous_response_id 的持久化会话延续状态与检查点恢复
- 三张指定 GPU 的路线各有验收凭据与解码/检索基准数字
- 发布清单绑定模型 SHA-256、容器摘要、SBOM 与验收凭据，可用脚本校验
- 仅绑定 loopback、bearer 认证、模型回退关闭的 fail-closed 设计

## 适用场景

- 在本地 RTX 5090/4090/3090 上运行长时间私密编码会话
- 会话需要跨服务重启保留上下文而不重发全部转录
- 要求模型不可用时失败而非回退到云端的部署

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Oh My Pi is the coding agent. NInfer
> L28: - **Explicit and durable.** Oh My Pi drives NInfer through stateful OpenAI Responses
> L97: Oh My Pi (coding-agent client) → OMP NInfer (qualified appliance and release layer) → NInfer

## 星数曲线

```mermaid
xychart-beta
    title "alphastorm/omp-ninfer 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-12-03", "2026-12-06"]
    y-axis "stars" 45 --> 53
    line [46, 48, 49, 50, 51, 52, 52]
```

2026-11-06 46 → 2026-12-06 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d51af82aba33` · [字段定义](../../DATASET.md)*
