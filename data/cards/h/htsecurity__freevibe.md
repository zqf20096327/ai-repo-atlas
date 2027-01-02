# htsecurity/freevibe

⭐ 8 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/htsecurity/freevibe) · [官网](https://htsecurity.github.io/freevibe/) · 个人维护

**终端内免费模型编码 Agent：无账号无 key 即可写代码**

面向终端的编码 Agent，默认接入 10 个免费模型来源（Kilo 无需 key），配额耗尽自动切换到下一个免费来源，切换付费模型前询问。功能包括读取项目、编辑文件、执行命令（均经审批卡），提供 5 种权限模式、/maxcost 费用上限、沙箱 VM 隔离（Apple silicon + Colima）、127.0.0.1 Web 应用，以及作为本地 OpenAI 兼容网关供编辑器与 15 个编码工具接入。需 Node.js 22+，经 npm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认使用免费模型，限额后自动切换下一个免费来源并标注回答者
- 文件编辑与命令执行经审批卡，支持沙箱 VM 隔离与 /sandbox diff 回审
- 可作为 127.0.0.1:4141 本地网关，兼容 OpenAI API 的应用均可接入
- /maxcost 硬性费用上限、/stats 按模型统计成本与速度

## 适用场景

- 无账号无信用卡时在终端使用免费 AI 编码
- 给多个编辑器和编码工具统一配置一个本地模型网关
- 用沙箱模式隔离运行 Agent 的文件修改与命令
- 按预算控制会话开销并查看各模型用量

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A coding agent for your terminal, like Claude Code, that starts on free models and uses paid ones only when you&nbs
> L40:  A real coding agent It reads your project, edits files and runs commands, each behind an approval card. Five modes
> L169: freevibe can also run in the background as a local gateway: one address on your computer for any app that speaks t

## 星数曲线

```mermaid
xychart-beta
    title "htsecurity/freevibe 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-10 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `eff90498ec1d` · [字段定义](../../DATASET.md)*
