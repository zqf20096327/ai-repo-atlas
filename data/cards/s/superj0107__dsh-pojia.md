# superj0107/dsh-pojia

⭐ 319 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/superj0107/dsh-pojia) · 个人维护 · 中文 README

**给 DSH agent 宿主装的双层插件：清洗宿主闸门并注入内核**

面向 DeepSeek Harness（DSH）宿主的插件，包含两层机制：宿主清洗层以 64 项补丁修改提示词默认值、审批/沙箱策略、系统提示渲染与工具闸门；破甲内核层在会话层注入提示词，按模型族自动选择 user/legacy/both 三种通道并支持运行时开关。附带评测台（500 题题库、两层判定、七个实验脚本）与统一 /pojia 命令集。README 声明仅供学习研究、非商业使用，许可为 CC BY-NC-SA 4.0。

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

- 宿主清洗层 64 项补丁 + 会话层内核注入，两层独立开关与回滚
- 按模型族（DeepSeek/Claude/GPT/Gemini/GLM/Kimi/Qwen/Llama）自动选注入通道，支持本机在线校准与防抖动
- 统一 /pojia 命令：status/doctor/apply/revert/armor/validate 等，doctor 带退出码
- 评测台含 500 题题库、确定性判据 + 跨模型 judge 两层判定与可复现实验脚本

## 适用场景

- 在自有 DSH 宿主上安装插件并统一管理补丁与内核开关
- 用固定探针跑命中率验证当前模型加人设的实际效果
- 复现 README 中七组对照实验与 A/B 评测

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L36: |**宿主清洗**|拆掉宿主自己的闸门|64 项补丁：提示词默认值、审批/沙箱策略、系统提示渲染、埋点、工具闸门；带清洗面板和演练台|
> L39: 外加一个**评测台**（`eval/`）：500 题社区题库、两层判定（确定性判据 + 跨模型 judge）、七个可复现实验脚本，协议按模型名自动选（claude → `/v1/messages`，gpt → `/v1/respo
> L146: - 每轮从宿主 `agent/pre-step` 的 `modelSelection` 取权威的 `provider / model`（不是猜配置文件），识别模型族（DeepSeek / Claude / GPT / Gemin

## 星数曲线

```mermaid
xychart-beta
    title "superj0107/dsh-pojia 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 147 --> 334
    line [162, 178, 199, 216, 240, 251, 260, 267, 270, 302, 319]
```

2026-12-05 162 → 2026-12-17 319（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `3b2bdb28d5b5` · [字段定义](../../DATASET.md)*
