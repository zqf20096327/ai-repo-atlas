# PrabhashNandan78/winfall

⭐ 4 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/PrabhashNandan78/winfall) · 个人维护

**Windows 语音+屏幕操作 Agent，OpenAI Skydive 的开源替代**

面向 Windows 的语音+屏幕 Agent：用户说或输入指令，程序截取屏幕、由所选模型逐行规划鼠标/键盘命令，每条命令经安全门校验后执行；默认 dry-run 仅展示计划，drive 模式需显式开启。通过 vendor:model 字符串接入多家模型服务商或本地模型，核心仅依赖 Python 标准库。提供浮动 orb 应用、CLI、MCP 服务器与远程 brain 服务器，另含交易配置档案（不下单、券商窗口仅 guide）。状态为 alpha（v0.5.0），部分功能标注待真机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音+屏幕输入，逐行规划并流式执行鼠标/键盘命令
- 默认 dry-run，真实输入需 drive 开关加 --live 确认
- 安全门：发送/删除/支付先确认，密码/OTP 拒绝输入
- MCP 服务器可供 Claude Code、Codex、Cursor 调用

## 适用场景

- 语音控制 Windows 完成打开应用、滚动、搜索等操作
- 在本地模型下让屏幕数据不出机器地驱动桌面
- 以 guide 模式让 AI 指点界面而不实际操作
- 接入交易终端做晨报、风控设置等辅助流程

## 场景标签

`GUI 自动化` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Winfall is a voice + screen agent for Windows in the style of OpenAI
> L9: free and open source (MIT), runs on Windows, and works with any model:
> L13: > **Status: alpha (v0.5.0).** 181 unit tests pass. v0.5.0 makes the

## 星数曲线

```mermaid
xychart-beta
    title "PrabhashNandan78/winfall 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b5dba9a73078` · [字段定义](../../DATASET.md)*
