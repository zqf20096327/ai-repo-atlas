# ashe-wb/fresh-critic

⭐ 4 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ashe-wb/fresh-critic) · 个人维护

**给 Pi/OMP 编码 agent 加装跨模型新鲜上下文对抗式代码审查扩展**

以 Pi/OMP 编码 agent 扩展形式运行：主 agent 完成修改文件的回合后，启动一个独立上下文、只读的审查子进程，用另一家族的本地共存模型或云端模型对 diff 做对抗式检查，产出 bug、需求遗漏、边界与安全缺陷清单；判定 FAIL 时将不超过 5 条阻塞项交回主模型修复。机制上包含内联行号源码打包、py_compile 与静态陷阱扫描的确定性预检、思考 token 预算上限、可配置审查轮次与回合数、防死循环与子进程清理。依赖 Node.js 22+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主 agent 修改文件后自动触发跨模型新鲜上下文审查，FAIL 时回传 ≤5 条阻塞项
- 零 token 确定性预检：py_compile 与内置静态 bug 陷阱扫描（<2s）
- 支持本地共存模型保温（可选 llama-swap 集成）与云端审查预设，会话中可热切换模型
- 提供 /critic 系列会话内命令与 /deep-plan 架构规划命令

## 适用场景

- 让本地小模型写代码时用不同家族的模型做交叉审查
- 云端前沿模型审查 + 本地模型修复的低延迟组合
- 多步 to-do 执行全部完成后再对完整 diff 做一次审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A fresh-context adversarial code reviewer and deep architect extension for **Pi** and **OMP (Oh My Pi)**.
> L5: After your main coding agent finishes a turn that edits files, `fresh-critic` launches a **fresh-context, read-only 

## 星数曲线

```mermaid
xychart-beta
    title "ashe-wb/fresh-critic 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `37f71c9a6d25` · [字段定义](../../DATASET.md)*
