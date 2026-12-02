# V-Songbird/hush

⭐ 54 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/V-Songbird/hush) · [官网](https://github.com/V-Songbird/foundry) · 个人维护

**让 Claude Code 回答更简短、格式一致的插件**

Hush 是 Claude Code 的附加插件，通过 plugin marketplace 安装，控制 AI 助手的回答形态：折叠过程中的进度消息为一行卡片，最终只输出一条包含结果、失败项与下一步的简短消息。提供 /hush:config 从 minimal 到 explainer 调节详细程度，可用自然语言自定义输出形状，支持 hush off/on 暂停与恢复。需 Claude Code 2.1.323+ 与 Node.js 22+；作者声明会略微增加每会话成本（约 8%），且输出形状是请求式约束而非强制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将工作过程消息折叠为单行，最终只留一条结果消息
- /hush:config 支持 minimal 至 explainer 五档及自然语言自定义
- 不阻断 blocker、待审批与未验证声明的展示
- 提供带全量批次数据的 benchmark 页面

## 适用场景

- 编码过程中减少 Claude Code 的过程性叙述
- 让多次会话的回答保持一致格式
- 专注阅读结果与下一步而非中间步骤

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Hush works in Claude Code only.
> L16: Hush is an add-on for Claude Code, the AI assistant that writes code for you. It makes every answer short, clear an
> L45:    /plugin marketplace add V-Songbird/foundry

## 星数曲线

```mermaid
xychart-beta
    title "V-Songbird/hush 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-10-30 54 → 2026-12-02 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `920f816125cd` · [字段定义](../../DATASET.md)*
