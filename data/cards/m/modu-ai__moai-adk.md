# modu-ai/moai-adk

⭐ 1,286 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护 · 中文 README

**Claude Code 内运行的计划→实现→验证→独立评审开发工作流工具包**

Rust 编写的单一二进制工具，在 Claude Code 中通过一个共享 moai skill 运行读取→计划→执行→验证→审计→同步的固定工作流。每个变更以本地卡片（moai card）为账本，在独立 git worktree 中实现，写入前检查写入范围；高风险变更须由未编写它的另一会话通过相同 head 提交后才落地。提供密钥保险库与轮换管理，可经同一启动器接入 z.ai GLM。宿主 Claude Code 需用户自行安装并登录；支持 macOS arm64、Linux x86_64、Windows x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 moai skill 覆盖完整工作流，卡片作为工作账本
- 高风险变更强制由未参与编写的会话独立评审
- git worktree 并行会话隔离与写入范围检查
- GLM 密钥管理：多密钥轮换、429 错误码处理

## 适用场景

- 让多个 agent 会话并行开发且合并互不冲突
- 为高风险变更引入作者之外的自动化独立评审
- 本地优先地跟踪每张变更卡片的检查命令与退出码

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L45: MoAI ADK runs Claude Code, which you install yourself and connect to your Claude account or to another provider suc

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1262 --> 1287
    line [1264, 1266, 1269, 1271, 1274, 1275, 1276, 1278, 1281, 1283, 1282, 1283, 1285, 1285]
```

2026-12-04 1,264 → 2027-01-02 1,285（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b98a3f8715c1` · [字段定义](../../DATASET.md)*
