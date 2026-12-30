# DevDock-AI/Speedy

⭐ 171 · C++ · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**面向消费级 GPU 的本地 LLM 推理引擎**

Speedy 是一个本地 LLM 推理引擎，定位为 Strata（MIT）的调优分支，在单卡或双卡消费级 GPU 与 Apple Silicon Mac 上运行 Qwen、DeepSeek、GLM、Mistral 等开源模型，支持最高 1M 上下文。机制上采用 MoE 专家缓存（常用专家留在显卡、其余放内存）与自训练的投机解码 drafter 加速；setup 脚本检测硬件自动生成配置，并运行新旧引擎对比测试择优。提供 OpenAI 与 Anthropic 兼容 API 供编码 agent 接入。许可为个人非商业用途，商业使用需书面许可；模型权重不含在内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家缓存 + 调优 drafter 的推理加速，单卡 RTX 5090 上给出实测吞吐数据
- 提供 OpenAI 与 Anthropic 兼容 API（http://127.0.0.1:8080/v1）
- setup 检测显卡与 RAM 自动写配置，并在新旧引擎间运行约三分钟对比择优
- 双卡最长 1M token 上下文，附带 950K 长度下的 needle 检索测试结果

## 适用场景

- 在本地游戏显卡上跑大参数 MoE 模型给编码 agent 提供后端
- 多轮长对话场景下保持长上下文推理速度
- 一张卡或两卡组合部署本地推理服务供多个客户端并发调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: Speedy LLM inference
> L115: Point OpenCode, Claude Code, Codex CLI or any OpenAI or Anthropic client at `http://127.0.0.1:8080/v1`
> L165: A model like these is a team of small experts, and each word needs only a few of them. Speedy keeps the busiest on

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30"]
    y-axis "stars" 145 --> 173
    line [147, 148, 149, 150, 152, 156, 157, 159, 162, 163, 164, 165, 167, 170, 171, 171]
```

2026-12-01 147 → 2026-12-30 171（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `dd4534af05c5` · [字段定义](../../DATASET.md)*
