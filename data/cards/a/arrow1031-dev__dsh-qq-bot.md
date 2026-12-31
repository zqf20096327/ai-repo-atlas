# arrow1031-dev/dsh-qq-bot

⭐ 15 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/arrow1031-dev/dsh-qq-bot) · 组织维护 · 中文 README

**把 QQ 消息接入 DSH Agent 的 Cordis 插件**

运行于 DSH（DeepSeek Harness）宿主的插件：通过 OneBot 11/12、Satori、Milky、QQ 官方机器人、acid-uds 六种协议对接 QQ 协议端，每个群聊/私聊映射为独立 DSH 会话并落盘。向 Agent 注册 11 个工具（联网搜索、抓网页、图片反搜、生图、表情包、读聊天记录、群管理等），并提供四路并集的权限体系、fail-closed 首次配置、Web 设置面板与流程授权动态码。仓库本身不含协议端，需另行准备兼容协议端；要求 Node ≥22.6 与 DSH 0.2–0.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种上行协议适配，切换协议仅为设置项
- 每个 QQ 会话一个独立 DSH 会话，可在 Web UI 打开继续聊
- 向 DSH 注册 11 个工具，覆盖搜索/抓取/识图/生图/群管理
- 四路权限并集 + 首次使用 fail-closed 配置门槛

## 适用场景

- 给 QQ 群和私聊接入 DSH Agent 对话能力
- 让 Agent 代管群务（禁言、踢人、撤回等）
- 在 QQ 里使用联网搜索、抓网页、生图等工具能力

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **把 QQ 接进 DSH：消息进来交给 Agent，回复发回 QQ。**
> L17: - **一套插件接六种协议**：OneBot 11（默认）/ OneBot 12 / Satori / Milky / QQ 官方机器人 / acid-uds（直连协议端 socket），换协议只是设置里的一个下拉。
> L72: 本仓库**不含协议端**：需要一个兼容协议端把 QQ 账号暴露成某种受支持的上行协议，插件再把消息接进 DSH。

## 星数曲线

```mermaid
xychart-beta
    title "arrow1031-dev/dsh-qq-bot 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-18", "2026-12-21", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-02 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8b6fc9bc564c` · [字段定义](../../DATASET.md)*
