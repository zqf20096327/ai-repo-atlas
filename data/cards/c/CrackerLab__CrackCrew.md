# CrackerLab/CrackCrew

⭐ 6 · Swift · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CrackerLab/CrackCrew) · 组织维护 · 中文 README

**多模型 AI 群聊与本地多 Agent 协作原生 macOS 桌面应用**

原生 SwiftUI 编写的本地优先桌面应用，将本机已登录的多个 AI CLI 驱动（agy/codex/opencode）与 OpenAI 兼容 API 拉入 iMessage/飞书式群聊界面：@mention 指派成员、可切换总控按序接力并互相审阅，共享任务文件夹、MEMORY.md 长期记忆与 Skill 库。内置 Git 静默快照与双模式回退、三档沙盒、本地 SQLite FTS5+向量+PageRank 混合检索星图、账单级 Token 用量看板。零云后端与遥测；要求 macOS 15+，需自备已登录的本机 CLI。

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

- @mention 多模型群聊：可切换总控、结构化接力（[[NEXT]]、隐式 Todo 板）与互相审阅
- 每轮静默 Git 快照，支持撤回文件+对话或仅撤回文件改动
- 本地混合检索星图：SQLite FTS5 BM25 + vDSP 向量 + RRF + 2-hop PageRank 扩散
- 账单级 Token/缓存命中统计与 52 周热力图，前缀缓存保护机制

## 适用场景

- 让 Claude、GPT、Gemini、DeepSeek 在同一工作目录接力完成编码/文档任务
- 用一个聊天界面替代多终端 CLI 窗口间的手动复制粘贴
- 需要本地留存数据、无云端后端的多 Agent 协作
- 按轮次回退 AI 对本地文件的修改

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  多模型 AI 群聊与本地多 Agent 协作桌面应用——把 Claude、GPT、Gemini、DeepSeek 拉进像 iMessage / 飞书 / 微信一样的协作群，共用一个文件夹接力干活。
> L23: **CrackCrew** 是一个 **100% 本地运行、零第三方后端** 的多模型 AI 群聊工作台（原生 macOS SwiftUI 编译）：
> L31: **CrackCrew** is an open-source, **local-first multi-agent group chat app** (native macOS). Instead of juggling sep

## 星数曲线

```mermaid
xychart-beta
    title "CrackerLab/CrackCrew 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-22 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `c776a80fe1f1` · [字段定义](../../DATASET.md)*
