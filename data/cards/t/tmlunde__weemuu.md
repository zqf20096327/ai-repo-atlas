# tmlunde/weemuu

⭐ 3 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/tmlunde/weemuu) · [官网](https://weemuu.com) · 组织维护

**自托管的多角色 AI 软件协作团队应用**

weemuu 在用户自己的 Linux/Mac 服务器上运行一组带角色与思维方式的 AI 同事（Tech Lead、Designer、Tester、Ops 等），任务按 brief、design、plan、build、verify、ship 流程推进，由看板展示各阶段状态。关键机制：所有变更需用户明确批准，命令执行需逐条授权；底层通过 Claude Code 执行工作，密钥保存在服务器侧。安装脚本不用 sudo、仅监听 127.0.0.1，依赖 PostgreSQL 16+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个具名角色（Duuni/Olli 等）按六阶段流程分工协作
- 变更与命令执行需用户逐条批准，看板跟踪任务状态
- 安装脚本不用 sudo、校验 sha256、仅监听 127.0.0.1
- 支持桌面与手机访问，并提供卸载脚本

## 适用场景

- 在自有服务器上运行一组 AI 同事协作完成软件任务
- 通过手机批准或否决 AI 团队的服务器操作请求
- 按看板流程管理 AI 参与的 brief 到 ship 全过程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: weemuu gives you a few AI colleagues on your own server. Each one has a face, a role and a way of thinking: a Tech L
> L17: Every task goes the same way: **brief, design, plan, build, verify, ship**. Each step has a weemuu who owns it, and
> L57: - PostgreSQL 16 or newer

## 星数曲线

```mermaid
xychart-beta
    title "tmlunde/weemuu 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `e059c76b8a0a` · [字段定义](../../DATASET.md)*
