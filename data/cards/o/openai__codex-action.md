# openai/codex-action

⭐ 1,375 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/codex-action) · 组织维护

**在 GitHub Actions 中安全运行 Codex CLI 的官方 Action**

一个 GitHub Action，用于在工作流中安装 Codex CLI 并通过安全代理配置 Responses API 访问。支持 API key（存为 GitHub Actions secret）或 GitHub Actions OIDC 两种认证方式；提供 prompt/prompt-file 输入、模型与推理努力选择、输出 schema、权限配置文件（permission profile）与四种 safety-strategy（drop-sudo/unprivileged-user/read-only/unsafe）控制 Codex 在 runner 上的权限。README 给出 PR 代码评审 bot 的完整示例。Windows runner 仅支持 unsafe 策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装 Codex CLI 并配置 Responses API 安全代理
- 支持 API key 与 GitHub Actions OIDC 两种认证（v1.14 后）
- 四种 safety-strategy 限制 Codex 在 runner 上的权限
- permission profile 控制文件系统与网络访问

## 适用场景

- PR 创建时自动触发 Codex 代码评审并回帖
- 在 CI 工作流中以受限权限运行 Codex 任务
- 自建 PR bot 替代使用 Codex cloud 的评审工具

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Run Codex from a GitHub Actions workflow while keeping tight control over the privileges available to Codex. This ac
> L5: Authenticate with an API key for your chosen provider (for example, `OPENAI_API_KEY` or `AZURE_OPENAI_API_KEY` if us
> L83: |`safety-strategy`|Controls how the action restricts Codex privileges. See Safety strategy.|`drop-sudo`|

## 星数曲线

```mermaid
xychart-beta
    title "openai/codex-action 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1310 --> 1375
    line [1315, 1317, 1319, 1324, 1325, 1326, 1325, 1328, 1329, 1331, 1335, 1338, 1340, 1341, 1343, 1348, 1358, 1360, 1363, 1367, 1370, 1370]
```

2026-12-03 1,315 → 2027-01-02 1,370（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `67d4ccecefcd` · [字段定义](../../DATASET.md)*
