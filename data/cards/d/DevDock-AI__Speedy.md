# DevDock-AI/Speedy

⭐ 170 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，供开发者本地运行模型**

面向消费级 GPU 的本地 LLM 推理引擎，通过 setup 脚本检测显卡与内存自动生成配置，下载模型并启动本地服务，暴露 OpenAI 与 Anthropic 兼容 API（127.0.0.1:8080/v1），可接入 OpenCode、Claude Code、Codex CLI 等编码 agent。采用专家分层显存/内存放置与 draft 推测解码机制，支持多卡与最高 1M 上下文。限制：许可证仅为个人非商业使用，商业用途需书面许可；AMD (HIP) 为实验性；部分模型（Muse/Mistral 5/GLM/DeepSeek）标注 experimental。基于 MIT 许可的 Strata 分叉。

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

- 自动检测显卡与 RAM 生成配置，setup 脚本一键下载模型并启动服务
- 提供 OpenAI 与 Anthropic 兼容 API，可接入主流编码 agent
- 支持多卡部署与最高 1M token 上下文（两卡）
- 内置新旧引擎对比自测（约三分钟）并保留更优者

## 适用场景

- 在游戏显卡上本地跑 Qwen/DeepSeek 等开源模型
- 把本地模型接入现有编码 agent 做代码补全
- 长文档/长对话场景下保持本地推理速度
- 为自有硬件生成调优配置并用工具脚本继续压测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L89: git clone https://github.com/DevDock-AI/Speedy.git speedy && cd speedy
> L115: Point OpenCode, Claude Code, Codex CLI or any OpenAI or Anthropic client at `http://127.0.0.1:8080/v1`
> L165: A model like these is a team of small experts, and each word needs only a few of them. Speedy keeps the busiest on

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 142 --> 172
    line [144, 145, 147, 148, 149, 150, 152, 156, 157, 159, 162, 163, 164, 165, 167, 170, 170]
```

2026-11-27 144 → 2026-12-26 170（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `08dfbbf28e96` · [字段定义](../../DATASET.md)*
