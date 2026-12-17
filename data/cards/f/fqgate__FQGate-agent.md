# fqgate/FQGate-agent

⭐ 290 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/fqgate/FQGate-agent) · 个人维护 · 中文 README

**为 Codex/Claude Code 等 AI 工具接入本机 A 股实时行情与 Level-2 数据**

FQGate 的开源 AI 接入项目，维护 Codex 与 Claude Code 插件入口、四个证券研究 Skill 和 MCP Apps 界面源码，通过本机运行的 FQGate 网关（默认监听 127.0.0.1:17281）向 AI 工具提供 A 股实时行情、K 线、Level-2 逐笔数据与资讯查询。插件源码以 AGPL-3.0-only 开源，FQGate 主程序则单独以编译包分发、适用随包许可。不提供持仓查询或证券交易功能，仅支持自选关注列表管理；由独立开发者维护，与同花顺无授权关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Level-2 数据接口：逐笔成交、逐笔委托、撤单等实时数据
- 一个 FQGate 实例可同时服务多个 AI 工具，默认仅监听本机地址
- 提供四个证券研究 Skill 与 MCP Apps 界面，支持 K 线与盘口展示
- 安装包提供 SHA-256 校验文件

## 适用场景

- 在 Codex 或 Claude Code 里直接查询 A 股实时行情和日 K 线
- 让 AI 读取 Level-2 逐笔数据做盘口与成交分析
- 汇总上市公司公告与市场资讯并标注信息时间
- 多只股票行情对比与条件选股研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: FQGate Agent 是 FQGate 的开源 AI 接入项目，维护 Codex 与 Claude Code 插件入口、四个证券研究 Skill 和 MCP Apps 界面源码。WorkBuddy、ZCode、OpenClaw
> L17: > 面向 AI 智能体的金融行情数据 MCP 终端
> L36: - **实时更新：** 由正在运行的 FQGate 获取行情，并通过查询或实时订阅接口提供给 AI 工具。

## 星数曲线

```mermaid
xychart-beta
    title "fqgate/FQGate-agent 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 277 --> 289
    line [278, 280, 281, 280, 279, 280, 281, 282, 283, 284, 285, 287, 288, 288]
```

2026-11-18 278 → 2026-12-17 288（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf09d11a8ec8` · [字段定义](../../DATASET.md)*
