# Sagargupta16/claude-cost-optimizer

⭐ 53 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Sagargupta16/claude-cost-optimizer) · [官网](https://sagargupta.online/claude-cost-optimizer/) · 个人维护

**为 Claude Code 用户评分配置并核算近 30 天用量成本**

围绕 Claude Code 的成本优化工具集：claude-rate 脚本流式执行，本地读取 ~/.claude 设置与对话记录，对项目配置按 7 类指标评分（A+ 到 F），统计近 30 天缓存命中率、按模型的标价支出并打印可粘贴的修复命令；另有 cost-mode 技能（去除冗余、建议更便宜模型、压缩输出以节省 token）、Web 端 Repo Analyzer / Cost Calculator / Badge Checker、MCP 成本服务器、hooks 与 VS Code 扩展。仅需 Python 3.10+，脚本只读本地文件。所有表面共享一份费率参考，并用 CI 与每周脚本对照 Anthropic 实时定价页校验漂移。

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

- claude-rate 一条命令本地评分配置并核算近 30 天用量成本，无需安装或注册
- cost-mode 技能提供 standard/lite/strict 三档省 token 模式，安全警告时自动关闭
- --what-if 可按其他模型重新计价已记录的 token，--strict 支持 CI 门槛
- 六份代码副本中的 344 个费率值由 CI 与每周实时定价漂移检查保持同步

## 适用场景

- 核算自己近 30 天 Claude Code 用量的花费与缓存命中情况
- 给项目仓库的 Claude 配置打分并获取修复命令
- CI 中设 token 预算门槛，超限即失败
- 在会话中启用省 token 模式并接收模型/预算提示

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **One command grades your Claude Code setup, prices your last 30 days of usage, and prints the fixes.** Nothing to 
> L90: `claude-rate` runs on your filesystem -- no signup, no install, no GitHub upload. The only requirement is Python 3.
> L124:  How the toolkit fits together, in three rows. Top row, what the tools read: any public repo, your repo (CLAUDE.md

## 星数曲线

```mermaid
xychart-beta
    title "Sagargupta16/claude-cost-optimizer 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-15"]
    y-axis "stars" 43 --> 54
    line [44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 53]
```

2026-11-16 44 → 2026-12-15 53（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3175dbdd891a` · [字段定义](../../DATASET.md)*
