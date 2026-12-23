# superj0107/dsh-pojia

⭐ 393 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/superj0107/dsh-pojia) · 个人维护 · 中文 README

**DSH agent 宿主的插件：降低拒答与交付不完整率**

面向 DSH（Node.js 宿主）的插件，包含三层机制：宿主清洗（61 项补丁修改审批/沙箱/系统提示等默认行为）、破甲内核（会话层注入提示词，按模型族选择 user/legacy/both 通道）、运行时守卫（llm/stream 流式拒答拦截、CoT 档位控制、轮次出口守卫、drift 补跑）。另提供 500 题评测台与 7 个复现脚本，实测数据用 deepseek-v4-pro 被测、跨模型 judge 判定。安装依赖 DSH 0.3.0-rc.4 与 Node/pnpm，支持 Windows/macOS/Linux 脚本安装与卸载。许可证为 CC BY-NC-SA 4.0。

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

- 流式拒答拦截与阶梯重采样、drift/承诺纠偏补跑
- 按模型族（DeepSeek/Claude/GPT/Gemini/GLM/Kimi/Qwen/Llama）自动选择注入通道
- 500 题评测台：确定性判据 + 跨模型 judge 两层判定
- 本地 HTTP 中继代理，支持 OpenAI Chat / Anthropic Messages / OpenAI Responses 三协议

## 适用场景

- 在 DSH 宿主中减少 agent 任务被拒答或半途交付的情况
- 对提示词改动做 A/B 评测与可复现实验
- 跨模型测试注入通道与交付率差异

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L43: |**宿主清洗**|拆掉宿主自己的闸门|61 项补丁：提示词默认值、审批/沙箱策略、系统提示渲染、埋点、工具闸门；带清洗面板和演练台|
> L44: |**破甲内核**|拆掉模型那头的拒绝|会话层注入，三种通道（user / legacy / both），按模型族自动选；运行时开关，热生效|
> L206: - 每轮从宿主 `agent/pre-step` 的 `modelSelection` 取权威的 `provider / model`（不是猜配置文件），识别模型族（DeepSeek / Claude / GPT / Gemin

## 星数曲线

```mermaid
xychart-beta
    title "superj0107/dsh-pojia 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 139 --> 416
    line [162, 178, 199, 216, 240, 251, 260, 267, 270, 302, 319, 342, 358, 368, 378, 385, 393]
```

2026-12-05 162 → 2026-12-23 393（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `546a1deee418` · [字段定义](../../DATASET.md)*
