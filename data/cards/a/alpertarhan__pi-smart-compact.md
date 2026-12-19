# alpertarhan/pi-smart-compact

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**给 Pi Coding Agent 提供跨压缩轮次的状态化上下文压缩扩展**

Pi Coding Agent 的扩展：在长会话中执行有状态压缩，归档旧工具输出为检索标记、以稳定 ID 维护决策/规则/待办的记录、生成可在预算内渲染的摘要，并支持从归档按需读回原文证据；摘要默认需人工审核，附 undo 备份恢复。通过 pi install 从 npm 安装，需 Pi 1.6.1+ 与 Node.js 22.19+。基准为 53 个离线回放点的字节数对比，作者注明未测量真实网络、价格或回答质量。可选 session 导航与项目记忆插件独立工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 归档-摘要分离：清理旧工具输出无需调用模型，保留指令与错误原文
- Block 引擎以稳定 ID 维护决策与待办记录，并对摘要做证据校验
- /smart-compact undo 可查看备份并恢复到新会话
- 离线回放基准：53 个压缩点，请求字节数较原生 Pi 减少 78.8%

## 适用场景

- 长编码会话中保留早期决策与待办事项
- 压缩后仍按需找回被归档的工具输出原文
- 压缩摘要先人工审核再应用，防止信息丢失

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Smart Compact is a stateful compaction engine for Pi Coding Agent.
> L20: Pi 1.6.1+ · Node.js 22.19+ · No memory server, extra runtime or add-on required.
> L23: pi install npm:pi-smart-compact

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-20 40 → 2026-12-19 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `94e18d66abfa` · [字段定义](../../DATASET.md)*
