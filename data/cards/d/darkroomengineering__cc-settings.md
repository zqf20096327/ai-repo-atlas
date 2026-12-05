# darkroomengineering/cc-settings

⭐ 56 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/darkroomengineering/cc-settings) · 组织维护

**为 Claude Code 与 Codex 安装团队规范、工作流与安全检查的配置包**

一个配置分发工具：通过安装器（npx/curl/PowerShell/git clone）将 Darkroom Engineering 团队的 agents、skills、hooks 与设置写入 Claude Code 与 Codex 的用户级配置，覆盖调试、审查、构建、验证、合入等任务工作流与破坏性命令拦截等安全规则。不安装订阅或账户，不替换未纳管的个人配置，提供 --light 精简层、--status 健康检查与 --rollback 回滚。维护者文档要求新增 skill 附带 eval 用例。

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

- 一键安装器将配置写入 Claude Code/Codex 用户级配置，并保留非纳管的个人配置
- 任务工作流技能：/fix、/build、/dr-review、/proof-of-work、/land、/handoff
- 后台聚焦 agents（explore/implement/test/review/security）分担跨文件与安全敏感任务
- 权限规则与 hooks 阻止 git push --force、rm -rf 等破坏性命令执行

## 适用场景

- 新机器一键获得与团队一致的 Claude Code/Codex 配置
- 让代码审查与合入流程经过统一的检查清单与构建/测试验证
- 将可复用的工作会话沉淀为团队共享的 skill 与规则

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: cc-settings gives Claude Code and Codex the Darkroom engineering team's standards, task workflows,
> L20: Codex CLI, or both. cc-settings configures those
> L209: - Settings live in `config/` as fragments that the installer merges into

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/cc-settings 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 56, 57, 56, 56]
```

2026-11-02 52 → 2026-12-05 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8a24658a4bce` · [字段定义](../../DATASET.md)*
