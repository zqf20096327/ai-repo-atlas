# unbreaking-lab/blunderbuss

⭐ 16 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/unbreaking-lab/blunderbuss) · [官网](https://unbreakinglab.org/project/blunderbuss) · 个人维护

**面向开发者的 LLM 编程任务执行器，以允许列表与 git 检查点约束代理行为**

以 Rust 编写、命令 `blb` 调用的 LLM 编程 harness：用户在 `blunderbuss.local.md` 中写任务指令与配置，工具执行前按 shlex 前缀白名单授权，任务开始时创建临时 git 提交使所有改动可逆，结束时提供保留/回退/重试选择器。任务通过 `check` 命令判定成败，支持 maxturns 上限与指数退避重试，完成后不生成 LLM 总结、不进行多轮对话。模型经由 genai crate 接入多家 provider，通过前缀与 API key 配置。安装途径包括 cargo、homebrew 与安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- shell 工具按白名单授权，shlex 前缀解析阻止命令注入式改写
- 基于 git 的检查点：任务开始建临时提交，每个改动可逆
- 支持 check/ready 命令、maxturns 上限与指数退避重试配置
- 通过 genai crate 支持 40 个 provider 前缀，含本地 ollama

## 适用场景

- 让 LLM 执行修复测试等编程任务，改动以 git 提交隔离便于回退
- 在编辑器中管理任务指令而非在终端与 LLM 对话
- 通过 check 命令自动验证任务是否真正完成

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: `blunderbuss` is a coding harness that acknowledges LLMs are dangerous, not just because they often take unexpected
> L24: - **Vendor agnostic:** `blunderbuss` is built on the `genai` crate, and so allows you to use any provider/model you
> L95: Here's a reference table for all the provider prefixes and their associated api key names, which you can provide ei

## 星数曲线

```mermaid
xychart-beta
    title "unbreaking-lab/blunderbuss 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 17
    line [6, 9, 12, 11, 15, 16, 16]
```

2026-12-03 6 → 2027-01-02 16（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `38e78afd2543` · [字段定义](../../DATASET.md)*
