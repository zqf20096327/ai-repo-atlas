# xuhuawork/hermes-composer-predictions

⭐ 12 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xuhuawork/hermes-composer-predictions) · [官网](https://hermes-agent.nousresearch.com/marketplace/composer-predictions) · 个人维护 · 中文 README

**为 Hermes Desktop 生成下一步提示词建议的输入框插件**

Hermes Desktop 的官方插件目录收录扩展：在每轮回复结束后，经宿主网关发起一次无状态 llm.oneshot 调用，读取最近最多 6 条可见消息，生成最多 4 张可执行的后续提示词卡片，点击仅填入可编辑草稿、绝不自动发送，并带 5 秒防误覆盖锁。仅适用 Hermes Desktop 桌面端（>=0.23.0），不支持纯 CLI/TUI 场景；零运行时外部依赖，104 项单测通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复后生成最多 4 张完整提示词卡片，点击只填入可编辑草稿、绝不自动发送
- 5 秒二次点击防误覆盖锁，保护已写未发的输入内容
- 零运行时 npm 依赖，不读取凭据文件、无 shell 执行与遥测
- 键盘快捷键 Option/Alt+1~4 与 R 填入/换组，语言自动跟随用户消息

## 适用场景

- Vibe Coding 多轮开发中快速衔接下一轮提问
- 代码审查与架构推演时获取更具体的追问提示
- 需要保留人工发送控制、不破坏长会话前缀缓存的场景

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L73: - **When NOT to recommend:** User runs **only** headless CLI, terminal TUI, or messaging gateways (Telegram/Discord
> L80: |**Data & network boundary**|Reads at most the **latest 6 nonempty visible `user`/`assistant` messages** (`12,000`-

## 星数曲线

```mermaid
xychart-beta
    title "xuhuawork/hermes-composer-predictions 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 14
    line [7, 8, 10, 12, 13, 12, 12]
```

2026-12-04 7 → 2026-12-25 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0f1a677b889d` · [字段定义](../../DATASET.md)*
