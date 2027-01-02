# saikiran-rs/tridem

⭐ 8 · Cuda · MIT · 推送 2027-01-01 · [GitHub](https://github.com/saikiran-rs/tridem) · 个人维护

**在多张平价 NVIDIA 游戏卡上运行 Mistral 95B 的推理引擎**

Tridem 是一个本地 LLM 推理引擎，将 Unsloth 的 GGUF 格式 Mistral 5 Nano（NemoChonk-Nano-95B-A7B 混合专家模型）分布到一张或多张 12 GB NVIDIA RTX 30/40/50 系列显卡与系统内存上，所有显卡与 CPU 协同处理每一层。通过 Docker 运行，以终端应用交互，提供 OpenAI API 兼容接口（262,144 token 上下文，支持思考、工具调用与图片输入）、浏览器聊天页面，并附带投机解码起草文件使回答速度提升约 1.8 倍。当前仅支持 Mistral 5 Nano，Qwen 模型尚在开发中。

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

- 多卡+CPU+内存协同计算单层，将 95B 模型分布到 12 GB 显卡
- OpenAI API 兼容接口，262K 上下文，支持工具调用与图片输入
- 提供终端管理应用、浏览器聊天页与远程监视模式
- 附带 mtp 起草文件实现投机解码（回答约 1.8 倍加速）

## 适用场景

- 在消费级 RTX 3060/3080 游戏电脑上本地运行 95B 大模型
- 为 agent 应用提供本地 OpenAI 兼容 API 后端
- 多张旧显卡的台式机组合显存跑大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Tridem runs Mistral 5 Nano (NemoChonk-Nano-95B-A7B, a mixture-of-experts
> L9: work on every layer together, instead of taking turns. It speaks the OpenAI API, with a 262,144-token context, think
> L76: - **Cards:** NVIDIA RTX 30, 40 or 50 series. One card, or two to four equal ones. 12 GB each or more is best; 10 GB

## 星数曲线

```mermaid
xychart-beta
    title "saikiran-rs/tridem 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4695ad5298d6` · [字段定义](../../DATASET.md)*
