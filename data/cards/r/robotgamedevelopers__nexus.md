# robotgamedevelopers/nexus

⭐ 3 · C++ · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/robotgamedevelopers/nexus) · 组织维护

**把多个 AI 代理召集到一个键盘驱动窗口统一对话**

nexus 是一个跨 macOS、Linux、Windows 的统一窗口客户端，通过全局快捷键（macOS ⌘-tilde，Linux/Windows Alt-tilde）唤起，让用户在同一窗口与多个 AI harness 对话；支持 ⌘-t/Alt-t 新建终端标签、⌘-1/2/3 切换标签、ESC 隐藏，并提供 /help 斜杠命令。安装方式为把仓库地址告诉你的 AI，由 AI 执行安装；安装时区分 admin（以用户凭据运行、可管理机器与 fleet）与 sandboxed（隔离密钥与文件）两种权限模式，首个 AI 默认 admin，后续默认 sandboxed，可事后修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键唤起的键盘驱动统一 AI 窗口
- 由用户的 AI 代为执行安装流程
- admin 与 sandboxed 两种权限模式，沙盒 AI 无法访问密钥与文件
- 支持标签切换与斜杠命令的终端式交互

## 适用场景

- 在多个 AI 编码代理间快速切换对话
- 希望沙盒运行部分 AI 以隔离本地密钥与文件
- 用键盘快捷键快速唤起/隐藏 AI 终端窗口

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Talk to all your AIs in one keyboard-driven window.** On macOS, press ⌘-tilde (the key left of 1) and your AIs are
> L9: Your AI follows the setup instructions and does everything for you on macOS, Linux or Windows.
> L11: It asks you one question: whether it should be admin or sandboxed. Admin runs as you, with your credentials, and ca

## 星数曲线

```mermaid
xychart-beta
    title "robotgamedevelopers/nexus 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f811ab87b950` · [字段定义](../../DATASET.md)*
