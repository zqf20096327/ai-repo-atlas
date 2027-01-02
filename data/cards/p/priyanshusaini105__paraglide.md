# priyanshusaini105/paraglide

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/priyanshusaini105/paraglide) · [官网](https://priyanshusaini105.github.io/paraglide/) · 个人维护

**Linux/Windows 语音桌面操作 agent：说话即执行**

用 Rust 编写的语音 computer-use agent：语音检测与 Whisper 转录在本机运行，短命令免模型即时执行，其余经一次模型调用转为动作；需要屏幕的任务交给截图 agent，从桌面无障碍树读取命名元素或从图片操作并自检结果。支持任务保存回放、MCP 暴露给其他 agent、风险步骤等待确认。默认经 OpenRouter 调用模型，也可配本地 OpenAI 兼容服务。当前为 proof of concept/public beta，Linux（GNOME on Wayland）为主，Windows/macOS 为预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Whisper 转录，音频不出本机，短命令停声后约 1 秒执行
- Linux 上从无障碍树读取按钮/字段/链接，多数步骤无需截图
- 任务保存为 routine，无模型秒级回放，不匹配时移交 agent
- 经 MCP 供 Claude Code、Cursor 等客户端调用

## 适用场景

- 语音口述让电脑打开浏览器、填表、比较选项
- 把重复操作存为 routine 一句话回放
- 让 Claude Code/Cursor 通过 MCP 操控桌面任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  a voice computer-use agent, in Rust, built for speed.
> L14: Paraglide listens all the time, transcribes on your machine as you talk, and acts on your
> L222: 1. **Hear.** Voice detection and Whisper run on your machine, so audio never leaves it.

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusaini105/paraglide 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-27", "2027-01-02"]
    y-axis "stars" 33 --> 44
    line [34, 39, 43, 42, 42]
```

2026-12-18 34 → 2027-01-02 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0e8d52937f62` · [字段定义](../../DATASET.md)*
