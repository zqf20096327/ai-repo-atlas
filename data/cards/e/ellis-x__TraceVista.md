# ellis-x/TraceVista

⭐ 104 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ellis-x/TraceVista) · [官网](https://tracevista.pages.dev/) · 个人维护 · 中文 README

**把 agent 长轨迹压缩为可交互地图与故事的开发者工具**

围绕 agent 会话日志的分层压缩与可视化工具：将数千条轨迹记录转换为系统状态→工作阶段→动作→原始记录四级联动视图，含决策地图、版本树、播放式走查与带引用的节点问答；检索类命令不调用模型，问答需自配 LLM 后端。以本地 CLI 加离线查看器形式提供，支持 Claude Code、Codex、Pi 会话日志及 OpenHands 轨迹导入，输出单个 .agent-state.json 可共享复开。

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

- 分层压缩：系统状态→工作阶段→动作→原始记录四级联动展开
- 节点问答带可点击引用，可回溯到原始证据
- 本地 CLI 转换生成离线 trace.html 查看器，检索命令无需模型调用
- 兼容 Claude Code/Codex/Pi 会话日志与 OpenHands 轨迹

## 适用场景

- agent 过夜运行后快速理清它试过哪些方案、为何放弃
- 审查 agent 产出的代码及支撑决策的证据
- 把轨迹导出文件发给协作者共同复盘

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L63: **Install → invoke → browse → query.** The local CLI packages the same conversion
> L88: no model calls. The viewer and existing plugin/cloud workflows are unchanged.
> L117: Works with **Claude Code, Codex, and Pi** session logs, **InferenceBench** traces, and **SWE-rebench OpenHands** t

## 星数曲线

```mermaid
xychart-beta
    title "ellis-x/TraceVista 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-23", "2027-01-01"]
    y-axis "stars" 101 --> 105
    line [102, 104, 103, 104, 104]
```

2026-12-03 102 → 2027-01-01 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ddc173bca63f` · [字段定义](../../DATASET.md)*
