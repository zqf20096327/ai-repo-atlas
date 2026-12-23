# modu-ai/moai-adk

⭐ 1,283 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护

**在 Claude Code 内运行计划→实现→验证→独立评审工作流的开发套件**

开源 Agentic Development Kit（v4 为 Rust 重写，单一二进制），通过一个共享 `moai` 技能在 Claude Code 内串联 read→plan→run→verify→audit→sync 工作流，以本地卡片（`moai card`）作为工作台账。每张卡片在独立 git worktree 中实现、写操作前做写范围检查；高风险变更需未经编写的另一会话通过确切 head 才落地。自带密钥保险库管理 GLM key 与轮换，安装器支持 macOS/Linux/Windows，宿主 Claude Code 需自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 moai 技能覆盖完整工作流，moai index-build 构建代码地图索引
- 独立评审机制：作者会话不评审自己的变更，高风险变更需他者 PASS
- moai key-set/key-use/key-which 管理 GLM key 绑定、轮换与 429 处理
- preview/apply 成对命令配 -revert 恢复，写前检查写范围

## 适用场景

- 用卡片驱动并行 AI 会话安全落地代码变更
- 需要作者之外独立评审高风险 AI 生成变更的团队
- 通过 z.ai GLM key 轮换降低 Claude Code 使用成本

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L49: MoAI ADK runs Claude Code, which you install yourself and connect to your Claude account or to another provider suc
> L105: - **Review by someone else.** The session that wrote a change never reviews it. A risky change lands only with ano

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1257 --> 1285
    line [1259, 1260, 1262, 1263, 1264, 1266, 1269, 1271, 1274, 1275, 1276, 1278, 1281, 1283, 1283]
```

2026-11-24 1,259 → 2026-12-23 1,283（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `71d5d45a2ed9` · [字段定义](../../DATASET.md)*
