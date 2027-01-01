# xintrace/piweb

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xintrace/piweb) · [官网](https://xintrace.github.io/piweb/) · 个人维护 · 中文 README

**pi coding agent 的本地轻量 Web 客户端**

面向 pi 编码 agent 的本地 Web 界面：直接读取 `~/.pi/agent/sessions` 的会话 JSONL 文件，并通过 `pi --mode rpc` 发送提示、转向/中止回合、切换模型与思考级别、管理会话与配置。功能覆盖三分栏布局、分支/书签浏览、SSE 实时更新、消息编辑重发与 fork、附件与多模态输入、`@` 文件引用、斜杠命令、内嵌终端（xterm.js + node-pty）与 Git diff 面板。依赖 Node.js ≥ 20.11 与 pi CLI，通过 npm 分发，本地运行于 127.0.0.1。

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

- 直接读取会话 JSONL 并经 `pi --mode rpc` 与 pi 通信
- 会话分支浏览器、书签、Edit & resend / fork
- 附件/图片拖放、`@` 文件引用、斜杠命令与 `!shell`
- 内嵌持久化终端（PTY 掉线保持、重连回放）

## 适用场景

- 在浏览器中管理并与 pi 编码 agent 会话
- 查看会话历史分支、diff 与 token/费用统计
- 多会话并行运行并接收完成/待响应通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A lightweight, light-themed local web client for the pi coding agent. piweb reads session JSONL files directly from 
> L21: Requires Node.js >= 20.11 and the `pi` CLI installed and available on `PATH`.

## 星数曲线

```mermaid
xychart-beta
    title "xintrace/piweb 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7de6130864d0` · [字段定义](../../DATASET.md)*
