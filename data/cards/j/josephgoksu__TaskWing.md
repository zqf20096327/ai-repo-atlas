# josephgoksu/TaskWing

⭐ 90 · Go · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/josephgoksu/TaskWing) · [官网](https://taskwing.app) · 个人维护

**多 agent 沙箱协作的编码任务编排 CLI，产出单个草稿 PR**

用 Go 编写的编码 agent 编排 CLI：将任务拆分为互不重叠的文件路径，由多个 agent 在 boat/Docker/local 沙箱中并行构建；由独立会话预先写好隐藏验收测试，构建结果在干净沙箱中考试，失败结果回传给对应 agent 修复，最终推出一个附考试结果、截图与 token/成本账单的草稿 PR。还提供 taskwing hunt 的多模型 ensemble 找 bug 命令。依赖 bash、git、claude CLI 与 gh，Windows 需 WSL。状态标注 early。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 隐藏验收测试机制：考试由未参与构建的独立会话编写，agent 不可见
- 多 harness 驱动 claude/codex/opencode/gemini/antigravity，含 stall watchdog 与同会话重试
- 多模型 ensemble 找 bug：taskwing hunt，每个保留 bug 需失败测试证明
- 为 Claude Code、Antigravity、Codex 提供原生插件，共享一个 SKILL.md

## 适用场景

- 跨多个文件或包的编码任务并行拆解执行
- 在合并前用隐藏测试检验 agent 产出
- 对支付等关键代码做多模型交叉找 bug

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Agents build your task in sandboxes, a hidden exam tests it, a fresh reviewer finds what is wrong, and the agents f
> L49: TaskWing drives `claude`, `codex`, `opencode` (`--standalone`), `gemini`, and `antigravity` (`agy`) across `boat`, 

## 星数曲线

```mermaid
xychart-beta
    title "josephgoksu/TaskWing 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 89 --> 91
    line [90, 90]
```

2026-12-04 90 → 2027-01-02 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `794066a684f2` · [字段定义](../../DATASET.md)*
