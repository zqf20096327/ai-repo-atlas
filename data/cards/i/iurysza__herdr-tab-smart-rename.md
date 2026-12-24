# iurysza/herdr-tab-smart-rename

⭐ 79 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iurysza/herdr-tab-smart-rename) · 个人维护

**为 Herdr 终端标签页自动生成任务上下文名称的插件**

Herdr 终端的标签页命名插件：读取标签页内运行的任务上下文，交由 Pi、OpenCode 或直连 OpenAI 兼容 API 的模型生成 2–4 个词的英文短名称，格式校验通过后更新标签；常见本地进程走确定性命名，手动命名的标签保持不动，模型命名会等待可读的用户请求再执行。支持本地与远程标签页、ctrl-shift-r 手动重命名、失败重试与备选 provider，请求上下文上限 4,500 字符并做密钥脱敏。安装需已装 Bun 1.2.23+ 与 Herdr 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模型来源：Pi、OpenCode、直连 OpenAI 兼容 API（内置 openai/deepseek 默认值）
- 常见进程确定性命名 + 模型命名等待清晰任务上下文，避免噪音标签
- 可选 fallback provider 在失败、超时或无效标签时重试一次
- 请求上下文封顶 4,500 字符，尽力脱敏密钥与本地 home 路径

## 适用场景

- 在多个并行 agent 会话间快速分辨哪个标签页在跑什么
- 给远程机器上的标签页自动命名
- 保持自己手动命名的标签不被覆盖

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: Name Herdr tabs automatically from the task running inside them.
> L73: 	Context -->|"Active task"| Model["Pi, OpenCode, or Direct"]
> L86: - **Pi**: uses Pi's connected providers and `models.json` definitions without running a Pi agent, tools, or extensi

## 星数曲线

```mermaid
xychart-beta
    title "iurysza/herdr-tab-smart-rename 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-10", "2026-12-24"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-25 77 → 2026-12-24 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6aafd9a22259` · [字段定义](../../DATASET.md)*
