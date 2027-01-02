# trillion-labs/trida-stack

⭐ 51 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/trillion-labs/trida-stack) · 组织维护 · 中文 README

**把自回归 LLM 转为块扩散模型并训练、部署的仓库**

包含两条独立技术栈：train/ 从预训练自回归 checkpoint 出发做块扩散 SFT（Fast-dLLM v2 风格，带 AR 辅助损失，保留可用 causal head），可选联合训练类型化决策头与图像输入；inference/ 为每个模型提供小型推理栈，在 SGLang、vLLM 或 MLX 上以 OpenAI 兼容 API 提供自推测解码（无损）、因果解码与类型化决策。训练输出为标准 HF causal LM checkpoint。另含 macOS SwiftUI 聊天应用 Zoro-1 Chat，本地运行、无需网络与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AR → 块扩散转换训练（FSDP2，保留 causal head 支持自推测解码）
- 一个 checkpoint 同时支持 SGLang/vLLM/MLX 三种后端、OpenAI 兼容 API
- 类型化决策输出（yes/no 概率、选项分布、评分）联合训练
- macOS 本地聊天应用，Apple Silicon 上离线运行，自推测解码提速

## 适用场景

- 把现有 Qwen 类自回归模型转成块扩散模型并训练
- 在 GPU 服务器上部署自推测解码推理服务
- 在 Mac 上离线运行带工具调用的本地 agent

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7:  Turn an LLM into a diffusion LLM.
> L8:  Train it, serve it on a GPU, or run it on your Mac with no internet. One open source repo.
> L78: |⚡|**`inference/<model>/`**|**nano-inference: one small, nanoGPT-style serving stack per model.** `inference/zoro-1

## 星数曲线

```mermaid
xychart-beta
    title "trillion-labs/trida-stack 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-12-30 50 → 2027-01-02 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7ca20c921993` · [字段定义](../../DATASET.md)*
