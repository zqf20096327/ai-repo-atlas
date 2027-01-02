# voygr-tech/placecall

⭐ 129 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**让 AI 代理打电话给商家的 MCP 连接器与技能插件**

PlaceCall 通过电话拨打美英加澳等 31 国商家，完成订位、取消、询问、报价等任务，返回结果标签、完整通话转录与录音；无号码时可按文字描述查找商家并生成通话简报。以 MCP 服务器与 Claude 技能/插件形式分发，支持 Claude Code、claude.ai、ChatGPT、Codex、Cursor 等 MCP 客户端接入；需在 voygr.tech 获取 API key 或经浏览器 OAuth 登录，首次注册赠送免费通话额度。部分选项（关闭录音、修改开场提示、列出通话）只能用 key 启用。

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

- 拨打 31 国商家电话并返回结果标签、转录与录音
- 无号码时按描述查找商家并撰写通话简报
- 提供 MCP 服务器与 Claude/Codex 技能，多客户端可接入
- 支持批量联系多家商家并逐项回收答案，通话中可转接给用户

## 适用场景

- 让代理代打餐厅订位、牙医预约等电话
- 向多家商家批量询价并汇总结果
- 需要人工接手时把通话转接到自己手机

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: PlaceCall makes AI phone calls for your agent: it calls businesses in the US, UK, Canada, Australia and 27 more coun
> L73: The Claude Code, Codex and Cursor plugins carry the skill and the PlaceCall
> L207: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 121 --> 129
    line [123, 122, 123, 124, 125, 126, 127, 128, 128]
```

2026-12-03 123 → 2027-01-02 128（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dec3ee63830d` · [字段定义](../../DATASET.md)*
