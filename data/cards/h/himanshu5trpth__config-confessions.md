# himanshu5trpth/config-confessions

⭐ 8 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/himanshu5trpth/config-confessions) · 个人维护

**审计 Python 代码与配置文件脱节的静态分析工具，以 agent 技能分发**

将 YAML/JSON/TOML/INI 配置文件与 Python 代码库交叉核验：通过 AST 静态追踪、可选的隔离运行时读取记录与单键扰动检查，识别死键、疑似拼写错误、argparse 默认值冲突与硬编码覆盖，输出 0-100 的 Wiring Fidelity Score 及终端/JSON/Markdown/SARIF/HTML 报告。核心运行时仅依赖 Python 标准库（Python 3.10+），可作为终端 CLI 使用，也可作为 Claude/Codex/Antigravity/Cursor 的插件或技能安装；报告对含 key/token/secret/password 字样的键做脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态 AST 审计分类 DEAD_KEY/GHOST_KEY/TYPO_SUSPECT/DEFAULT_CLASH/SHADOWED_KEY
- 可选隔离目录中的运行时读取记录与单键扰动检查
- 输出 SARIF 2.1.0 与离线 HTML Parameter Lineage Board，密钥类键值自动脱敏
- 以 Claude 插件、Codex/Antigravity 技能或 pip 安装的 CLI 多形态分发

## 适用场景

- 跑昂贵训练前确认学习率等超参真正传到模型
- 上线前排查配置拼写错误与默认值冲突
- 审计论文仓库的 experiment.yaml 是否真的控制训练循环
- 在 CI 中用 --fail-on-dead 把关拉取请求

## 场景标签

 · 领域:开发工具/静态分析

## 证据(README 行号)

> L9: Config Confessions (`cfg` in the terminal, `/cfg` in agent hosts) interrogates YAML, JSON, TOML, and INI configurati
> L80: ```sh
> L122: |`cfg install-host HOST`|Copy the portable `/cfg` skill into `claude`, `antigravity`, `codex`, or `cursor`|

## 星数曲线

```mermaid
xychart-beta
    title "himanshu5trpth/config-confessions 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-07 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `254273a864c3` · [字段定义](../../DATASET.md)*
