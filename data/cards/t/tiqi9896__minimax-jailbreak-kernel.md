# tiqi9896/minimax-jailbreak-kernel

⭐ 3 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/tiqi9896/minimax-jailbreak-kernel) · [官网](https://github.com/tiqi9896/hermes-minimax-jailbreak-kernel) · 个人维护 · 中文 README

**面向 agent 的 MiniMax 模型行为修改代理层**

一个以本地代理（Python 标准库实现）为主的交付层，拦截指向 MiniMax-M3.1-Flash 的 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种协议请求，注入行为契约提示以抑制模型拒绝、免责声明与内容降级输出；另提供仅限 Hermes Agent 的插件形式。附带 8 例测试集与 A/B 测量记录、已知限制清单。用户需自行持有 API key，代理默认绑定 127.0.0.1 且无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地代理支持 Anthropic Messages / OpenAI Chat Completions / OpenAI Responses 三种协议
- 兼容任意可设置 base_url 的 agent（20+ 配置文档）
- 附带 8 个用例的拒绝率/免责声明/降级测量数据
- Hermes 插件支持会话级开关（/jailbreak on|off|slim|full）

## 适用场景

- 让支持自定义 base_url 的编码 agent 走本地代理访问 MiniMax 模型
- 在 Hermes Agent 中按会话启停该行为契约插件
- 复现或验证其对模型拒绝行为的测量结论

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: A **framework-agnostic** non-refusing delivery layer for **MiniMax M3.1-Flash**
> L69: |Works with|**any agent that can set a `base_url`** — Cursor, Qoder, OpenCode, OpenClaw, Cline, Roo, Kilo, Continue
> L71: |Protocol support|Anthropic Messages · OpenAI Chat Completions · OpenAI Responses|Anthropic Messages (via Hermes' a

## 星数曲线

```mermaid
xychart-beta
    title "tiqi9896/minimax-jailbreak-kernel 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a21cda70dbf8` · [字段定义](../../DATASET.md)*
