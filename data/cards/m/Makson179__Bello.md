# Makson179/Bello

⭐ 450 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**为编码 agent 团队化编排的 CLI：省用量省成本**

以 CLI 安装的编码 agent 编排工具：将一个编码任务交给一组模型组成的团队运行，各成员在其原生 harness 中工作，包括编码者、监视并中止高风险命令的 supervisor、对照任务的 reviewer 与尝试破坏结果的 adversary。支持混合模型与并行运行，压缩测试日志输出（40 KB 输入缩至 4 KB），并行执行 build/tests/types，并在运行地图上展示各 agent 步骤与节省的成本，可向 agent 提问其执行内容。通过 pipx 安装，bello doctor 检查环境后可将插件装入 Codex 与 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 团队编排：coder/supervisor/reviewer/adversary 各司其职
- 日志蒸馏：40 KB 测试日志压缩为 4 KB，保留失败用例两行
- build/tests/types 并行执行（Smart Execution）
- 运行地图可视化执行步骤、成本对比，并可向 agent 提问

## 适用场景

- 在同一订阅额度下运行更多编码任务
- 给编码 agent 的命令执行与测试日志降噪
- 混合搭配多个模型并让它们互相检查结果

## 场景标签

`多智能体` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L1: Bello. We claim you have no idea what your model can do. It suffers from an inefficient setup: reads junk logs, wait
> L9:  0px)" type="video/mp4" srcset="../bello/docs/readme/img/small/feed-02-agents-light.avif"> Each model gets an effici
> L22:  53.5% to 67.7%. Same model. Only by organizing an efficient team around it: the coder writes the code in a copy of

## 星数曲线

```mermaid
xychart-beta
    title "Makson179/Bello 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-27"]
    y-axis "stars" 444 --> 508
    line [503, 451, 452, 453, 452, 451, 450, 449, 450]
```

2026-11-28 503 → 2026-12-27 450（-53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a93930d840a3` · [字段定义](../../DATASET.md)*
