# Softjey/claude-profiler

⭐ 18 · TypeScript · MIT · 推送 2026-10-26 · [GitHub](https://github.com/Softjey/claude-profiler) · [官网](https://www.npmjs.com/package/claude-profiler) · 个人维护

**为 Claude Code 会话做耗时分析：模型/工具/等待时间终端拆解**

读取 Claude Code 保存在 ~/.claude/projects/ 的会话记录，在终端 UI 中按回合、工具与子代理拆解耗时：模型响应、工具调用、用户审批等待与未归类时段。提供七个标签页（总览、工具、模型、时间线、上下文、Hooks、子代理），支持 --json 输出配置文件。可选安装 hooks 记录审批时间、首 token 时延等转录中没有的细节；macOS 另有菜单栏应用，可监视正在运行的全部会话并按空闲阈值释放内存。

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

- 读取 Claude Code 已有转录文件，按 model/tools/you/unaccounted 拆解耗时
- 七标签页终端 UI，支持按工具/回合/子代理下钻，并可 --json 输出
- 可选 hooks（18 个事件）补充审批时间、重试、首 token 时延等度量
- macOS 菜单栏应用监视全部运行中会话，支持自动释放空闲会话内存

## 适用场景

- 分析某次 Claude Code 会话时间花在模型、工具还是等待上
- 排查最耗时的工具调用并查看其输入
- 在菜单栏查看当前各会话的 token、CPU、内存占用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L8: See where the time went in a Claude Code session: how much was the model, how much was
> L9: tools, how much was you. It reads the transcripts Claude Code already saves in
> L124: |Overview|The time split, and what each bucket holds: your prompts and how long each took to write, the unaccounte

## 星数曲线

```mermaid
xychart-beta
    title "Softjey/claude-profiler 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 19
    line [14, 15, 17, 18, 18]
```

2026-12-20 14 → 2027-01-02 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b970b82fbc81` · [字段定义](../../DATASET.md)*
