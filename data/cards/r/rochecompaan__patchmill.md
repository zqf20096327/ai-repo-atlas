# rochecompaan/patchmill

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rochecompaan/patchmill) · [官网](https://patchmill.dev) · 个人维护

**把 issue 追踪器中的议题转成 pull request 的 AI agent 软件工厂**

Patchmill 读取 issue 追踪器中的议题，通过 AI 编码代理（Pi）完成分诊、撰写设计与计划、编写代码并开启 pull request，用户负责审查与合并。核心程序只负责启动代理、跟踪议题与校验结果；具体工作方式由仓库中的 Skills（Markdown 指令文件）定义，可编辑或替换。工作流含 planning gate、dry-run、无人值守 run 模式与交互式控制台，本地运行于仓库克隆，通过 gh/tea CLI 对接 GitHub、Forgejo 或 Gitea，需 Node.js 24+、Git 2.38+ 与模型提供方账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 议题经分诊、认领、规划、实现、移交五步流转为 pull request
- Skills（Markdown 指令文件）定义代理各阶段行为，可编辑或指向自有技能
- 支持 planning gate（spec/plan 单独开 PR 审批）与 --dry-run/--plan-only 模式
- 无人值守 run 模式含退避等待、冲突自动解决与 systemd 示例

## 适用场景

- 让编码代理自动把 issue 列表批量转化为待审查的 PR
- 在 PR 之前增加 spec/plan 审批关卡控制自动化范围
- 交互式控制台中与代理协作规划并推进单个议题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Patchmill turns issues in your issue tracker into pull requests. It uses an AI
> L11: edit them, or point Patchmill at your own skills. The Patchmill program itself
> L45: Patchmill has two parts. A small kernel (the core program) starts Pi, claims

## 星数曲线

```mermaid
xychart-beta
    title "rochecompaan/patchmill 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-23"]
    y-axis "stars" 19 --> 28
    line [20, 21, 22, 23, 24, 25, 26, 27, 27]
```

2026-11-24 20 → 2026-12-23 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48757804663b` · [字段定义](../../DATASET.md)*
