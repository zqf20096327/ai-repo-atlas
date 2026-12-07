# redhat-community-ai-tools/harness-eval

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/redhat-community-ai-tools/harness-eval) · 组织维护

**为 AI 编码 agent 配置提供确定性检查的评估工具**

针对 AI 编码 agent 运行所用配置（指令文件、skills、commands、hooks、MCP 配置、agent 定义、pipeline harness）的确定性检查工具。自动检测仓库使用的工具，构建统一组件图并运行 93 条确定性规则，按 block/policy/signal/advice 四类效果组织，提供 harness-autonomy、harness-gate、harness-security、harness-lint 四个命令及可选 LLM 评审。默认离线、不执行被扫描文件内容。面向使用 agent 驱动开发流程（ADLC）的团队，可接入 GitHub Actions 等做自动合并决策的输入。通过 PyPI 安装，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 93 条确定性规则跨 13 类别，离线运行、结果可复现
- 自动检测 Claude Code、Cursor、Copilot、Gemini CLI 等 9 类工具配置并构建组件图
- harness-autonomy 输出 PASS/FAIL/REVIEW_REQUIRED 三种裁决及可审计的证据块
- 支持 GitHub Action、Tekton Task、pre-commit hook 等多种接入形式

## 适用场景

- 在自动合并策略中检查 agent 配置是否损坏或扩大信任边界
- 安全评审前筛选应重点阅读的配置项
- 对 agent 配置做 lint 与健康度检查

## 场景标签

`编码 Agent` `模型评测` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L9: Deterministic checks for the configuration that AI coding agents run with:
> L13: builds one component graph across them, and runs 93 deterministic rules
> L42: pip install harness-eval

## 星数曲线

```mermaid
xychart-beta
    title "redhat-community-ai-tools/harness-eval 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 31 --> 39
    line [32, 35, 36, 37, 38, 38]
```

2026-11-07 32 → 2026-12-07 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4151435b7699` · [字段定义](../../DATASET.md)*
