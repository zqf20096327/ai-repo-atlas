# jens-duttke/agent-monitor-for-claude

⭐ 25 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jens-duttke/agent-monitor-for-claude) · 个人维护 · 中文 README

**本地桌面监控窗口：实时查看 Claude Code 智能体状态与成本**

面向在本地并行运行多个 Claude Code 会话的开发者：以桌面窗口按项目分组展示各会话的实时状态（工作中、等待用户、阻塞、已完成）、估算美元成本、模型、主机与负载曲线，并支持一键聚焦到对应窗口、查看计划步骤、工具调用、未提交改动与会话连接图。工作方式为只读解析 Claude Code 写入 ~/.claude/ 的本地会话文件与进程列表，除可选的更新检查外无网络连接。提供 Windows 免安装可执行文件；Linux 无预编译版本，需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Needs you / Stopped / Running 分组的会话列表与项目分组视图
- 每会话估算成本、prompt cache 倒计时与 80% 预算信号
- 连接图展示 subagent、工作流、后台进程与会话间消息
- 只读运行、离线可用、无遥测，读取 ~/.claude/ 会话数据

## 适用场景

- 同时跑多个 Claude Code 会话时快速看出哪些在等我处理
- 跟踪各会话的token成本与预算消耗
- 查看某个 agent 的子任务、后台命令与机器负载
- 双击直接跳转到目标会话窗口处理权限请求

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A local desktop window that shows every running Claude Code agent at a glance - grouped by project, with each agent'
> L121: Agent Monitor reads the session files Claude Code writes locally and the process list. See docs/how-it-works.md.

## 星数曲线

```mermaid
xychart-beta
    title "jens-duttke/agent-monitor-for-claude 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `15280545a54a` · [字段定义](../../DATASET.md)*
