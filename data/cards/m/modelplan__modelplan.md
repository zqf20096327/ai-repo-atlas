# modelplan/modelplan

⭐ 41 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 个人维护 · 中文 README

**帮 AI 编码订阅者查看各模型配额、重置时间并选择模型与推理档位**

ModelPlan 以 macOS 菜单栏应用、网页、Skill、Claude Code/Codex 插件与单二进制 CLI 等入口，提供编码模型在各推理档位下的能力、成本与任务时长排名，并给出推荐的★档位及升档的收益/成本倍数。其 Skill 与 CLI 读取本地 Claude Code、Codex 等 5 小时与每周配额窗口（不上传），生成升档/降档建议；数据来自每数小时重建并校验的公开发布物，客户端只读不计算。代码 MIT，数据 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型各自推荐档位（★ effort）排名，标注升一档的能力增量与成本倍数
- 本地读取 Claude Code/Codex 配额窗口，生成升/降档与重置提醒
- 单二进制 CLI 提供 lineup/effort/history 等子命令，并测量自身 tok/s 速度
- Skill 兼容 Claude Code、Codex、Cline、Amp 等 15+ agent

## 适用场景

- 在剩余配额内决定该用哪个模型和推理档位
- 查看各编码订阅计划的 5 小时/每周窗口与官方重置时间
- 在自己的 agent 中查询模型选型与配额建议

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Which AI coding model should you use, at which reasoning effort, and is one more step up worth it?**
> L35: - **In your tools.** One open-source Skill for any agent, plugins for Claude Code and Codex, and a single-binary CL
> L118: |Your quota|no|local Claude Code and Codex windows, never uploaded|

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-20 41 → 2026-12-19 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b9682ed9e46` · [字段定义](../../DATASET.md)*
