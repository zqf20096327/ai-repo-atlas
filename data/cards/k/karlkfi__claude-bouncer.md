# karlkfi/claude-bouncer

⭐ 14 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/karlkfi/claude-bouncer) · 个人维护

**为 Claude Code 提供五个 PreToolUse 命令守卫插件**

面向 Claude Code 用户的插件集：以五个 PreToolUse 钩子读取命令参数而非命令名，分别拦截越界文件读写、受保护分支提交/推送、指向生产环境的 kubectl/helm/terraform 等变更命令、丢失退出码的管道命令、以及占用主线程的前台轮询。每个插件独立安装，支持以环境变量前缀声明理由的 override，拦截原因回传给模型并附带改写建议；判定完全基于命令字符串与本地配置，无网络与模型调用。Python 3.9 起步，经 marketplace 安装。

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

- 五个独立 PreToolUse 守卫插件：workspace/branch/prod/exit-status/foreground
- deny 时将改写建议回传给模型，不打断操作者；ask 交由人工确认
- 环境变量前缀式 override，理由记入会话记录；/friction-report 统计规则命中频率
- 五插件共享一套 shell 解析器（vendored 副本 + CI drift 检查）

## 适用场景

- 限制 Claude Code 只在当前工作区内读写文件
- 阻止 agent 向受保护分支或生产环境执行变更命令
- 修复命令管道中被吞掉的退出状态
- 把慢命令自动转入后台以避免会话阻塞

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 🛡️ **Guard rails for Claude Code: five `PreToolUse` guard plugins in one marketplace.**
> L20: These five plugins are `PreToolUse` hooks that read the command arguments instead.
> L204: **Will this slow my session down?** A guard runs once per tool call and answers from the command string plus local

## 星数曲线

```mermaid
xychart-beta
    title "karlkfi/claude-bouncer 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61b6a535e51f` · [字段定义](../../DATASET.md)*
