# mertkayacs/jevalt

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mertkayacs/jevalt) · [官网](https://jevalt.mertkayacs.com) · 组织维护

**英/土/德三语 4B 决策模型：对给定选项输出校准概率**

JevAlt 是一组三个开源权重 4B 决策模型（英语 Deem-4B、土耳其语 Karar-4B、德语 Wähler-4B），基于 Intern-Decision-4B（Qwen3.5-4B 底座）经 LoRA 训练。输入一段情境与候选选项，模型经一次前向从 next-token logits 为每个选项输出概率；支持 choice（最多 62 选项）、score（2-10 级）、noul（yes 概率）三类问题，可选 abstain/coverage/reasoning 扩展。仓库含 jevalt 服务器与 CLI、训练与 GGUF 导出代码；Q4_K_M 构建在 CPU 上峰值约 3 GB 内存，服务器实现 POST /v1/systemone 供 Jev 客户端本地使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 4B 模型各对应一门语言，每个选项输出校准概率与置信值
- Q4_K_M GGUF 构建在 CPU 上运行，峰值约 3 GB 内存
- 实现 POST /v1/systemone 的 Jev API，兼容现有 Jev 客户端
- 训练数据、全部记录决策与 390 条在线测试请求发布在 Hugging Face

## 适用场景

- 对工单、邮件等文本按给定选项做分类与概率输出
- 在 CPU 上本地运行小型决策模型服务
- 使用现有 Jev 客户端指向本地服务器
- 对土耳其语或德语决策任务使用对应语言的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L33: JevAlt is a set of three open-weights 4B decision models: Deem-4B for English, Karar-4B for Turkish and Wähler-4B f
> L183: A decision model reads a situation, chooses from options you supply and returns a probability for each one. JevAlt

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/jevalt 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-12", "2026-12-09", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 44
    line [7, 8, 9, 10, 40, 41, 40, 41, 41]
```

2026-10-29 7 → 2026-12-27 41（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `38b62ba24794` · [字段定义](../../DATASET.md)*
