# lthoangg/OpenAgentd

⭐ 221 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的桌面编程代理客户端：可视化监督每步工具调用与代码改动**

开源桌面应用，内嵌编码代理：用户指定文件夹与任务，代理进行规划、读取、编辑代码并运行测试，界面展示每次工具调用、diff 与花费。机制包括先出计划再执行（Plan 标签页可逐段评论并批准）、将子任务分派给多份代理副本（本目录/worktree/其他仓库）、/btw 侧问不污染代理上下文，以及扫码连接手机端远程跟进。自带后端无需额外启动，也提供纯 CLI 模式用于脚本与 CI。从源码构建需 Bun、Rust 与 Zig。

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

- Plan 标签页逐段评论计划，支持 Approve 与 Approve and keep going
- 多代理分派：子任务交给自己副本，各自独立会话并回传报告
- /btw 侧问机制，回答不进入代理上下文
- 扫码连接手机应用，可远程回复、批准或停止

## 适用场景

- 让代理在本机为项目添加功能并跑测试，改动留待人工审查
- 在 CI 中用 agentd run 脚本化执行代码审查或总结任务
- 离开电脑时通过手机端跟进并批准代理的请求

## 场景标签

`编码 Agent` `多智能体` `代码审查` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OpenAgentd is an open-source coding agent that runs on your own computer and shows its work.** Give it a folder a
> L63: Open **OpenAgentd**, connect a model on the first screen (an API key, a ChatGPT, Copilot or Grok sign-in, or a loca

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-25", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-16"]
    y-axis "stars" 215 --> 222
    line [216, 217, 218, 219, 220, 221, 221]
```

2026-11-17 216 → 2026-12-16 221（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a3b91833ce17` · [字段定义](../../DATASET.md)*
