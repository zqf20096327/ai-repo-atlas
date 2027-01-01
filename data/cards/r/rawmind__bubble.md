# rawmind/bubble

⭐ 5 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rawmind/bubble) · 个人维护

**在 Mac 上以 VM 沙箱隔离运行 AI 编码代理的 CLI 工具**

bubble 将项目文件夹完整复制到一台虚拟机（内含锁定容器）中，AI 编码代理（如 Claude Code）在副本上工作，用户通过 export --dry-run/--apply 审查并决定是否将改动带回真实文件。提供 .bubbleignore 排除敏感文件、沙箱内登录持久化、presets 定制工具配置。用 Go 编写，通过 Homebrew 安装，要求 Mac（Apple Silicon 主题标签）。README 明确提示：代理仍可能外传其可读取的内容，需人工审查改动。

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

- 项目复制进 VM+锁定容器，代理仅在副本上工作，导出前可 dry-run 查看
- 锁定的权限表：代理无法访问真实文件、Mac 登录凭据或从 Mac 提交/推送
- .bubbleignore 可排除 .env 等敏感文件不进入沙箱
- preset claude-code 一条命令在沙箱内安装 Claude Code 并保留登录

## 适用场景

- 让 Claude Code 在本地项目上自动修 bug、跑测试而不直接改动我的文件
- 给代理受限的密钥和网络访问，隔离其对 Mac 其余部分的访问
- 导出前审查 diff，再决定是否应用改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: bubble copies your project into a sandbox: a virtual machine with a locked-down container inside.
> L26: `--preset claude-code` installs Claude Code in the sandbox.

## 星数曲线

```mermaid
xychart-beta
    title "rawmind/bubble 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `239901bf3d69` · [字段定义](../../DATASET.md)*
