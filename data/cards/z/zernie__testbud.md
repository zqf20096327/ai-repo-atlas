# zernie/testbud

⭐ 22 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zernie/testbud) · [官网](https://testbud.dev) · 个人维护

**给 Claude Code 配置做体检与测试的 CLI 工具**

面向使用 Claude Code/Codex 的开发者：审计 CLAUDE.md/AGENTS.md、skills、hooks 与 subagents 是否真实存在并被启用，输出 A-F 健康分（Truthfulness/Triggering/Structure/Safety 四维），并以沙箱测试验证钩子是否真正拦截、skill 是否遵守声明的工具。audit/lint/test 三条命令不调用模型、无网络请求；eval 在用户已有订阅上跑真实模型对比。npm 分发，macOS/Linux，Node 22.12+。Codex 部分检查仍在开发中。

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

- audit/lint/test 不需 API key、不做网络调用，本地只读运行
- 沙箱内验证 hook 是否真的拦截（如 rm -rf、force-push）
- eval 在用户已有 Claude/Codex 订阅上做 A/B 对比，结果存 lock 文件供 CI 复核
- init 以纯文件方式安装 skills/hooks/CI 检查，git revert 可整体撤销

## 适用场景

- 检查仓库里 CLAUDE.md 引用的脚本、规则和工具是否真实生效
- 在 CI 中固化检查，防止 agent 配置悄悄失效
- 用真实模型评测某个 skill 是否达到它宣称的效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: testbud[^name] checks that every linter rule, file, script and tool your harness names exists and is switched on. I
> L122: |`audit`|How healthy is my setup? (A to F)|No, it only reads[^audit]|
> L157: A hook can run and still block nothing. A skill can load and still use tools it didn't declare. A plain "did it ru

## 星数曲线

```mermaid
xychart-beta
    title "zernie/testbud 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 23
    line [18, 20, 21, 22, 22]
```

2026-12-13 18 → 2026-12-20 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fe6ff2fce296` · [字段定义](../../DATASET.md)*
