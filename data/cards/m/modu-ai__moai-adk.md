# modu-ai/moai-adk

⭐ 1,282 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护 · 中文 README

**在 Claude Code 内运行计划→实现→验证→独立审查工作流的开发工具包**

以单个 Rust 二进制与一个共享 `moai` skill 在 Claude Code 内运行 read→plan→run→verify→audit→sync 工作流：每项变更领取本地卡片（moai card）并在独立 git worktree 中实现，写入前检查写作用域；高风险变更须由未写该代码的另一会话通过后才落地。提供密钥管理（key-set/key-use/key-list）接入 Claude 或 z.ai GLM，处理 429 限流。支持 macOS arm64、Linux x86_64、Windows x86_64，从安装脚本或源码获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 `moai` skill 覆盖 read/plan/run/verify/audit/sync 六阶段工作流
- NeXT-Flow 卡片账本：并行会话各自隔离 worktree，仅落地一次
- 独立审查机制：作者会话不能审查自己写的变更
- GLM 密钥轮换与 429 限流处理（[1302]/[1308]）

## 适用场景

- 让多个 agent 会话并行开发且互不冲突地合并变更
- 为高风险变更引入非作者会话的独立审查
- 通过 z.ai GLM 密钥轮换运行 Claude Code 会话

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L99: - **One skill, one workflow.** A single `moai` skill covers read, plan, run, verify, audit and sync inside Claude C
> L132: - Host: Claude Code, and z.ai GLM through the same launcher

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1261 --> 1285
    line [1263, 1264, 1266, 1269, 1271, 1274, 1275, 1276, 1278, 1281, 1283, 1282, 1282]
```

2026-11-27 1,263 → 2026-12-26 1,282（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1b297234adb3` · [字段定义](../../DATASET.md)*
