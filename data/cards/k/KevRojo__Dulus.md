# KevRojo/Dulus

⭐ 2,391 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/KevRojo/Dulus) · [官网](https://dulus.ai/benchmarks) · 个人维护

**桌面与终端的多模型 AI agent，带记忆与多 agent 协作**

开源的终端 AI agent（pip 安装）与闭源的桌面应用：agent 在文件、shell、浏览器、屏幕中执行任务，操作前请求确认；支持最多 26 个不同模型 agent 的 Round Table 协作、按 profile/project 分层的持久记忆、缓存优化的推理请求。可接入 40+ provider 集成、本地模型或官方托管模型（Fuel 余额计费），并提供 OpenAI 兼容 API。终端版 GPLv3 开源，桌面应用源码不公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型 Round Table：最多 26 个 agent 共享任务板协作并汇总单一回答
- 市场内置约 1,900 个 MCP 服务器、约 69,000 技能、1,946 插件，Auto-adapt 转为原生工具
- 40+ provider 集成，支持本地模型与自有 API key，/model 对话中切换模型
- 分层持久记忆：过期标记、新替旧、归档不删除

## 适用场景

- 让 agent 在本地文件与终端中自动完成编码和修复任务
- 用自有 API key 或本地模型免费运行桌面 agent
- 通过 Telegram 从手机继续同一个 agent 会话
- 给不同模型分配任务并汇总多方意见做决策

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L41: > Dulus is an AI agent for your desktop and terminal. It works in your files, your shell, your browser and your scr
> L156: ### Any model
> L205: |**Get it**|github.com/KevRojo/Dulus · `pip install dulus`|dulus.ai/download|

## 星数曲线

```mermaid
xychart-beta
    title "KevRojo/Dulus 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 318 --> 2592
    line [507, 547, 571, 605, 639, 668, 697, 745, 778, 822, 862, 911, 957, 990, 1018, 1070, 1102, 1143, 1166, 1200, 1228, 1267, 2394, 2401, 2403, 2395, 2395]
```

2026-11-08 507 → 2026-12-08 2,395（+1,888）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9defcea31bd0` · [字段定义](../../DATASET.md)*
