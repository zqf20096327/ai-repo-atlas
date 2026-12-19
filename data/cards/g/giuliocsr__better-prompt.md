# giuliocsr/better-prompt

⭐ 14 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/giuliocsr/better-prompt) · 个人维护

**给 Claude Code 用户的提示词改写 skill：把草率指令转成可执行规格**

以单个 Markdown 文件形态分发的 Claude Code skill：读取全局偏好、项目记忆与当前连接的 MCP 工具清单，将用户输入的粗糙提示词改写为含意图、成功标准、非目标、边界情况与验证方式的任务规格，输出变更台账后按规格执行，并以逐项证据收尾，未完成项置顶标记 NOT DONE。附带 A/B 基准测试（152 次配对运行，报告故障率 10.5%→1.3%，作者注明 p≈0.25 且差距幅度未紧密锁定）。安装为 git clone + install.sh 复制到 ~/.claude/skills/；基准测试需 claude CLI 且以 --dangerously-skip-permissions 运行。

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

- 单文件 SKILL.md，无依赖，可复制到任意加载 skill 的 agent
- 读取全局偏好、项目记忆与实时 MCP 工具清单生成任务规格
- 规格冻结为文件，含检查点、不可逆操作守卫与完成审计
- 附带可复现的 A/B 基准（prove.sh）与确定性打分脚本

## 适用场景

- 把随手写的开发任务指令整理成可核查的规格再执行
- 长时间自主运行的大任务加守卫与检查点
- 对比原始提示词与改写后提示词的任务完成率

## 场景标签

`提示工程` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Rewrites the prompt you typed into the one you meant — then runs it. It knows your global prefs, your project's me
> L39: ./install.sh     # copies the skill to ~/.claude/skills/better-prompt/
> L50: Copy `skill/SKILL.md` wherever your agent loads skills. The skill itself

## 星数曲线

```mermaid
xychart-beta
    title "giuliocsr/better-prompt 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 15
    line [14, 13, 14, 14]
```

2026-12-10 14 → 2026-12-19 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e6aaeb1c32b2` · [字段定义](../../DATASET.md)*
