# jeffkk23/agent-office

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jeffkk23/agent-office) · [官网](https://jeffkk23.github.io/agent-office/) · 个人维护 · 中文 README

**本地 LLM 与编码 agent 的可视化监控办公室面板**

以 Web 仪表盘形式将本地运行的 Ollama、LM Studio、Claude Code、Codex 及自定义脚本的实时状态集中展示：忙碌/空闲布局图、待审批红色标记（通过 Claude Code hooks 采集）、内存占用与可再加载数估算、GPU 满载可视化模式、VRAM 与 tok/s 预估、7 天本地 SQLite 历史与离线资源建议。仅依赖 Python 3.9+ 标准库，默认绑定 127.0.0.1，不做遥测；支持 EN/ZH 界面切换，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 忙碌/空闲实时布局图，空闲模型入 lounge、待审批亮红色 APPROVE 徽章
- Memory Guard 追踪 RAM/VRAM，估算可再容纳的模型/agent 数量
- 针对 10 个开源权重预设的 VRAM/KV-cache/解码速度预估
- 一行 API 将任意脚本或 bot 接入面板

## 适用场景

- 同时运行多个本地 LLM 与编码 agent 时查看谁在忙、谁在等审批
- Mac 上排查空闲模型占用内存导致卡顿的问题
- 下载前估算模型在不同硬件上的 VRAM 与速度

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **A tiny virtual office for your local LLMs and coding agents.**
> L26: Running Ollama, LM Studio, Claude Code, Codex, and background scripts at the same time turns your machine into a me
> L66: - **Live busy vs. idle floorplan.** Idle models and agents relax in the top lounge (cafe, sofa with a studio cat th

## 星数曲线

```mermaid
xychart-beta
    title "jeffkk23/agent-office 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `174f27851122` · [字段定义](../../DATASET.md)*
