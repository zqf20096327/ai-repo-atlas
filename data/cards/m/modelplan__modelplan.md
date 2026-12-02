# modelplan/modelplan

⭐ 41 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 组织维护

**为 AI 编码用户推荐模型、推理档位与套餐用量的工具集**

ModelPlan 从公开基准与官方页面构建经校验的发布数据，回答“用哪个编码模型、哪个推理档位、套餐是否值得升级”。提供网页、Skill（兼容 Claude Code/Codex 等 agent）、Claude Code 与 Codex 插件、单二进制 CLI（macOS/Linux）。机制：每模型给出性价比最优的★推荐档位、该档位榜单及每步升级的收益/成本倍数；Skill 与 CLI 只读本地 Claude Code/Codex 配额文件，绝不改用户设置；MIT 开源、匿名无遥测。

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

- 每模型标注★推荐档位及升级一步的能力增益与成本倍数
- Skill/CLI 只读本地 5 小时与周配额窗口，数据不上传
- 一份 Skill 适配 Claude Code、Codex、Cline、Amp 等 15+ agent
- 提供免密钥只读 API、llms.txt 与 ICS 日历

## 适用场景

- 重构前问 agent 该用哪个模型和档位
- 配额窗口将重置时决定该升档还是降档
- 比较各编码套餐的价格、配额、错峰时段与重置时间

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L35: - **In your tools.** One open-source Skill for any agent, plugins for Claude Code and Codex, and a single-binary CL
> L131: Every client reads only ModelPlan's verified public publication and the quota files your harness already writes lo
> L159: Current coding models from OpenAI, Anthropic, Google, xAI, Zhipu, Moonshot (Kimi), Xiaomi, MiniMax, Meta, Alibaba,

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 41, 41]
```

2026-10-30 41 → 2026-12-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3fdfcc6afe05` · [字段定义](../../DATASET.md)*
