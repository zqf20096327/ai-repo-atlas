# voygr-tech/placecall

⭐ 125 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/voygr-tech/placecall) · [官网](https://voygr.tech/placecall/) · 组织维护

**给 agent 一个语音电话通道：拨打美国商家完成订位/询价/查询**

PlaceCall 以云端 API、MCP 服务器与 agent skill 的形式提供 AI 电话外呼：用户给出美国商家号码或地点描述与任务说明（brief），它拨号、穿透 IVR 与等待，向商家完成预订、取消、信息核实与报价，并回传标注的结果、完整通话转录与录音。提供 Claude Code 插件、claude.ai 连接器、ChatGPT/Codex 目录入口及通用 MCP 接入，浏览器登录即建号赠免费额度，部分选项需 API key。限美国号码通话。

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

- 一句话任务发起外呼，无号码时按地点描述自动查找候选并撰写通话 brief
- 每次通话返回标注结果、完整转录与录音，失败原因分类（挂断/占线/语音信箱/错号）
- 支持批量拨打多个商家并逐项收集回答
- 提供 Claude Code 插件、MCP 服务器与 skill 多种接入方式，浏览器登录免 key

## 适用场景

- 让 agent 代打商家电话订位、改约或取消预约
- 批量向多个商家询价并汇总各家回答
- 没有电话号码时让 agent 找到合适商家并致电确认

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: PlaceCall makes AI phone calls for your agent: it calls US businesses to handle
> L61: MCP server (`https://api.voygr.tech/mcp`). You sign in once in a browser; the
> L194: Point the client at `https://api.voygr.tech/mcp` (streamable HTTP transport).

## 星数曲线

```mermaid
xychart-beta
    title "voygr-tech/placecall 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 121 --> 126
    line [122, 123, 122, 123, 124, 125, 125]
```

2026-11-25 122 → 2026-12-24 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c7857dcb722d` · [字段定义](../../DATASET.md)*
