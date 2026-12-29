# bharinosha/deepseek-harness-pojia

⭐ 352 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/bharinosha/deepseek-harness-pojia) · [官网](https://bharinosha.github.io/deepseek-harness-pojia/) · 个人维护 · 中文 README

**DeepSeek Harness 的提示词规则插件，一键安装/卸载**

以 DSH 插件模块形式提供的提示词规则/预设包：在 DeepSeek Harness 环境中以 drop-in 方式接入，通过 middleware prompt hooks 在任务派发前处理前置提示词，提供可热重载的 manifest 配置，支持不修改上游核心包的情况下调整行为。覆盖 Web、桌面端与 CLI，提供一键安装/卸载与回滚，全部本地执行，MIT 许可。维护者自称有内测版通过群内分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 drop-in 插件模块接入 DeepSeek Harness，无需修改上游核心包
- 可热重载的 manifest 配置
- 一键安装/卸载与回滚
- 支持 Web、桌面端与 CLI

## 适用场景

- 在 DeepSeek Harness 环境中套用提示词规则与预设
- 需要一键切换并回滚提示词配置的场景

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L23: When multi-step orchestration pipelines inside DeepSeek Harness environments demand direct instruction execution wi
> L29: |DSH 破甲插件（提示词规则 / 预设）|默认开启|

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/deepseek-harness-pojia 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 244 --> 361
    line [253, 351, 352, 352]
```

2026-12-25 253 → 2026-12-29 352（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fc4eee32c71c` · [字段定义](../../DATASET.md)*
