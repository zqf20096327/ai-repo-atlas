# adidotai/liarliar

⭐ 3 · JavaScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/adidotai/liarliar) · 个人维护

**让编码 Agent 用运行回执证明「已完成」的 Claude Code 钩子**

一个 Claude Code 技能加 Stop 钩子插件：凡是修改过文件（含 shell 编辑）的回合，Agent 必须附上真实执行过的命令回执；钩子将回执与实际命令台账比对，识别五种失实情况（无回执、幽灵命令、过期证明、失败报通过、无证明的 GO），命中后把 Agent 打回重做。仅依赖 Node.js 18+，无网络、无遥测、无依赖；钩子强制仅限 Claude Code，其他约 70+ 编码 Agent 仅以技能说明形式生效。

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

- Stop 钩子比对命令台账与回执，识别五种失实「done」
- 每回合最多 2 次打回，内部错误放行；诚实 NO-GO 不拦截
- 无网络无依赖，两个 Node 脚本（297 行）实现
- LIARLIAR 环境变量提供关闭开关

## 适用场景

- 让编码 Agent 声称测试通过时必须附真实运行回执
- Claude Code 工作流中防止「未运行就说修好」的情况
- 在多款编码 Agent 中以技能说明形式约束验证习惯

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **Liar liar, tests on fire.** Your coding agent says "done". liarliar makes it prove it.
> L50: Every turn in which your agent changed files (with its edit tools, or a shell edit like `sed -i`) must end with a r
> L90: - `hooks/liarliar.mjs log` runs after every shell command (Bash or PowerShell) and file edit, and appends to a per-

## 星数曲线

```mermaid
xychart-beta
    title "adidotai/liarliar 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1913d46c7f29` · [字段定义](../../DATASET.md)*
