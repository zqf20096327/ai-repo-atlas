# rushikeshg25/cool-code

⭐ 10 · Go · 推送 2026-12-31 · [GitHub](https://github.com/rushikeshg25/cool-code) · 个人维护

**终端与桌面用的编码 Agent：追踪 bug、改代码、跑测试、审 Git diff**

用 Go 编写的编码 Agent，提供 CLI 与原生 Gio 桌面两种形态，两者共享会话记录。核心机制：无需预先建索引即随工作搜索项目；每类工具（编辑、shell、浏览器等）有独立权限规则（/permissions 可设 ask/deny）；编辑默认可直接应用，命令执行与 Git 提交默认需批准；支持 /review、/checkpoint、/compact 上下文压缩、subagent 报告与集成浏览器检查。单轮可用 --print/--json 脚本化调用，需自备 provider API key，不支持订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需建索引的项目搜索，本地 scan 列出语言/框架/入口点
- 按工具粒度的权限系统（ask/deny 规则，/yolo 临时跳过）
- 编辑预览带凭据脱敏，shell/commit 默认需批准
- CLI 与 Gio 桌面共享会话，支持 --continue/--resume 恢复

## 适用场景

- 在终端让 Agent 追踪 bug 并生成修复与回归测试
- 代码变更前后用 /review 审查 Git diff
- CI 或脚本中以 --json 单轮方式调用编码问答
- 在桌面端用集成浏览器与 diff 面板核对 Agent 的工作

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: **Cool-Code** is a coding agent for your terminal and desktop. Ask it to
> L19: works, so you can start without building an index. The CLI and native Gio
> L66: Cool-Code sends your prompt and the context it reads to your provider.

## 星数曲线

```mermaid
xychart-beta
    title "rushikeshg25/cool-code 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `03f285890470` · [字段定义](../../DATASET.md)*
