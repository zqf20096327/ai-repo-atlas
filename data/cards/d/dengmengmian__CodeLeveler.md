# dengmengmian/CodeLeveler

⭐ 141 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**在本地仓库工作的编码 Agent CLI，生成可审查的代码改动**

CodeLeveler 是本地优先的编码 Agent：在用户的工作区读取代码、编辑文件并运行测试，改动以可审查的 diff 形式留存在本地。提供终端 UI、CLI 直接执行任务（leveler run）、会话恢复（resume）与目标验收（/goal）等入口，并内置 Bots/Workers/自动化/群组协作的持久化机器人体系与审批权限机制（Auto/Restricted/Full 三档）。通过 OpenAI 兼容接口接入多家模型服务商，会话记录保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地工作区内读代码、改文件、跑测试并输出可审查 diff
- 终端 UI + CLI 脚本化 + 会话恢复多种任务入口
- Bots/Workers/群组协作与无人值守任务的版本化授权审批
- Auto/Restricted/Full 三档权限边界，安装包含 SHA-256 校验

## 适用场景

- 让 Agent 定位并修复失败的测试
- 用脚本创建常驻 Bot 定期做代码审查
- 多 Bot 分工协作处理开发任务并审查交接证据

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A coding agent that works in your local repository
> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te
> L53: |Run a task directly from a shell or script|`leveler run "find and fix the failing tests"`|

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 139 --> 164
    line [162, 150, 141, 141]
```

2026-12-04 162 → 2027-01-02 141（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `578cdc4e74a0` · [字段定义](../../DATASET.md)*
