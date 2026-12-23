# voideditor/void

⭐ 28,680 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/voideditor/void) · [官网](https://voideditor.com) · 组织维护

**开源 AI IDE：团队共享 agent 记忆与技能的开发环境**

Void 是一个开源 AI IDE，仓库包含完整源码。核心机制围绕团队协作：项目记忆按账号/团队/项目目录组织，每个 Markdown 文件记录记忆内容、作者与来源会话，全队可读；技能（Skills）以 SKILL.md 形式存于项目设置中，agent 通过 `read_skill` 读取共享指令，并带编辑冲突保护。数据同步基于 Supabase，README 给出迁移脚本与 GitHub Actions 上的桌面端 e2e 测试流程。此前版本基于 VS Code 构建，现仍可从旧提交查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 团队项目记忆：按账号/团队/项目分层存储并可实时同步
- 共享技能机制：agent 通过 read_skill 读取团队指令
- 基于 Supabase 的 Realtime 同步与迁移脚本
- README 提供 e2e 测试的 GitHub Actions 运行方式

## 适用场景

- 团队成员共享项目记忆与上下文
- 为团队 agent 维护统一的技能指令库
- 从源码构建和参与该项目开发

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Void is the open source AI IDE. Work with swarms, review bots, and manager agents.
> L22: ## Team project memories and skills

## 星数曲线

```mermaid
xychart-beta
    title "voideditor/void 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 28675 --> 28694
    line [28683, 28684, 28686, 28689, 28692, 28693, 28680, 28677, 28676, 28680]
```

2026-12-13 28,683 → 2026-12-23 28,680（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ad79da0afc43` · [字段定义](../../DATASET.md)*
