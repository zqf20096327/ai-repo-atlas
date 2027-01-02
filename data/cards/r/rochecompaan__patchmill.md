# rochecompaan/patchmill

⭐ 27 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rochecompaan/patchmill) · [官网](https://patchmill.dev) · 个人维护

**AI agent 驱动的软件工厂：将 issue 自动转为 pull request**

Patchmill 读取 issue 跟踪器中的 issue，通过 AI 编码 agent（Pi）完成分诊、撰写系统设计与实现计划、编写代码，并开启 pull request 供用户审查合并。工作流由 Markdown 格式的 Skills 文件定义，可编辑或替换；内核程序只负责启动 agent、推进 issue 状态与检查结果。运行在本地仓库克隆中，通过 gh CLI 支持 GitHub，通过 tea CLI 支持 Forgejo/Gitea。需要 Node.js 24+、Git 2.38+ 及 Pi 支持的模型供应商账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 自动流转：分诊打标→认领→规划→实现→交接 PR
- Skills（Markdown 指令文件）定义并定制 agent 各阶段行为
- 支持规划门控：spec/plan 可单独开 PR 审批后再写代码
- 支持无人值守运行与交互式控制台两种模式

## 适用场景

- 让 agent 自动处理 backlog 中标记为 agent-ready 的 issue
- 在规划阶段通过门控 PR 审批设计文档再放行实现
- 用 systemd 常驻运行器持续分诊和执行 issue

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Patchmill turns issues in your issue tracker into pull requests. It uses an AI
> L46: Patchmill has two parts. A small kernel (the core program) starts Pi, claims

## 星数曲线

```mermaid
xychart-beta
    title "rochecompaan/patchmill 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2027-01-02"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-12-04 23 → 2027-01-02 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fc5292e9bdfc` · [字段定义](../../DATASET.md)*
