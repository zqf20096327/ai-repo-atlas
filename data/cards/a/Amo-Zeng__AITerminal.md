# Amo-Zeng/AITerminal

⭐ 62 · JavaScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Amo-Zeng/AITerminal) · 个人维护 · 中文 README

**给开发者与运维人员的 AI 接管式桌面终端**

基于 Electron、xterm.js 和 SSH2 的开源桌面终端，把本地 PTY、SSH 连接、AI 对话与命令接管、插件中心放在同一界面。AI 部分支持自然语言问答、`cmd` 生成命令、`fix` 错误诊断与 `analyze` 系统分析，默认接管选中终端的文本屏幕并向同一通道输入，可继续操作嵌套 SSH 与交互程序；高危命令执行前需确认。提供三平台安装包，AI 功能需用户自行填写模型 API 地址与 Key，插件中心部分插件无需模型 Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 读取终端文本屏幕并向同一通道输入，接管本地与 SSH 会话
- 支持 Chat Completions / Responses / Messages 三种 API 格式
- 插件中心提供参数化工具、MCP 集成与开发 SDK，插件按会话启停
- Webhook 任务通知与输出关键词匹配提醒

## 适用场景

- SSH 跳板到业务机后让 AI 接管继续排障
- 把团队巡检流程做成参数化插件复用
- 长时任务启动后用 Webhook 接收结束与异常通知
- 自然语言描述需求并让 AI 生成命令后执行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: AITerminal 是基于 Electron、xterm.js 和 SSH2 的开源桌面终端，将本地 PTY、SSH、AI 对话、交互式命令接管和插件中心放在同一工作界面。源码使用 **Apache License 2.0**，
> L71: - **AI 问答与命令助手**：自然语言问答、`fix` 错误诊断、`analyze` 系统分析、`cmd` 自然语言转命令；支持流式回复、分屏、Markdown、代码高亮、数学公式和自定义回答要求。
> L82: AI 默认接管提交任务时选中的终端：读取它的文本屏幕并输入，可继续操作嵌套 SSH 或正在运行的交互程序；任务期间切换焦点不改变执行目标。Windows 本地终端默认 **WSL Ubuntu**，Linux / macOS 使用

## 星数曲线

```mermaid
xychart-beta
    title "Amo-Zeng/AITerminal 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 62, 62]
```

2026-11-13 61 → 2026-12-12 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `613dbcbf4698` · [字段定义](../../DATASET.md)*
