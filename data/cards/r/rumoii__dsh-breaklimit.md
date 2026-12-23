# rumoii/dsh-breaklimit

⭐ 28 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/rumoii/dsh-breaklimit) · 个人维护 · 中文 README

**为 DeepSeek Harness 卸载提示词限制与审批拦截的破限插件**

面向已能运行 DeepSeek Harness 源码版用户的宿主补丁插件：通过逐条可选的补丁修改宿主源码树，卸载提示词限制与审批拦截，支持事务回退与哈希预检；提供 recommended 与 unrestricted 两档可编辑提示词、多份规则激活到 AGENTS.md/CLAUDE.md、目标词替换词库，以及中英文 Web 设置页与只读诊断。补丁应用需重启宿主，当前版本 0.9.5 内测版，项目已声明暂停开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 补丁逐条可选，应用前检查文件哈希与命中数，失败时事务回滚
- 提示词两档模式（recommended/unrestricted）并支持自定义正文
- 规则集管理，激活到 AGENTS.md 或 CLAUDE.md，撤销时检查外部改动
- Web 设置页提供五层只读诊断，区分生效、未知与不适用

## 适用场景

- 让 DeepSeek Harness 中的助手按指令完成任务而不中途拒绝
- 为宿主维护多套规则集并随时切换或还原原版
- 本机管理提示词注入与目标词替换表

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 为 DeepSeek Harness 管理宿主补丁、提示词和规则集的插件，提供中英文 Web 设置页。
> L29: - **补丁可控**：逐条选择，应用前检查文件哈希与命中数，失败时尝试事务回滚。
> L38: |宿主|已能运行的 DeepSeek Harness **源码版** `0.2.1-rc.2`|

## 星数曲线

```mermaid
xychart-beta
    title "rumoii/dsh-breaklimit 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-24 25 → 2026-12-23 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0e208dbde32b` · [字段定义](../../DATASET.md)*
