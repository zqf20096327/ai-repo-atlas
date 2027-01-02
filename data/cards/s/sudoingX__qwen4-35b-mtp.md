# sudoingX/qwen4-35b-mtp

⭐ 122 · Shell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sudoingX/qwen4-35b-mtp) · 个人维护

**用两个 llama.cpp 旗标开启 Qwen4 MTP 头，加速本地解码**

一个围绕 llama.cpp 的配置与基准工程：unsloth 的 Qwen4-35B-A3B GGUF 内置 MTP 头，通过 `--spec-type draft-mtp --spec-draft-n-max` 两个旗标启用推测解码。仓库提供 serve.sh（启动前检查引擎/分片/显存，OOM 时自动缩窗重试）、probe.py（单卡 A/B 测速）、depth.py（窗口深处测速），并维护一张由社区 PR 贡献的跨硬件配对 A/B 速度表，覆盖 NVIDIA/AMD/Intel/Apple Silicon。要求 llama.cpp b12969+，服务以 OpenAI 兼容 API 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 llama.cpp 旗标启用 GGUF 内置 MTP 头实现推测解码加速
- serve.sh 启动前检查引擎、模型分片与 VRAM，OOM 自动缩减窗口重试
- probe.py / depth.py 提供配对 A/B 测速，社区贡献多硬件速度表
- 以 OpenAI 兼容 API 服务任何 chat UI 或 agent

## 适用场景

- 在本地 GPU 上加速 Qwen4-35B-A3B 的推理解码
- 测试自己的显卡并提交测速数据到速度表
- 用长上下文窗口（最高 1M）跑本地对话或 agent 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Two llama.cpp flags turn on the multi-token-prediction head that already ships inside unsloth's Qwen4-35B-A3B GGUF. 
> L5: `serve.sh` starts it with the measured config and checks the engine, the model and the VRAM before and after the sta

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/qwen4-35b-mtp 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 131
    line [27, 29, 32, 33, 32, 33, 35, 36, 45, 75, 107, 121, 122, 122]
```

2026-12-10 27 → 2027-01-02 122（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `68ae6bb7693a` · [字段定义](../../DATASET.md)*
