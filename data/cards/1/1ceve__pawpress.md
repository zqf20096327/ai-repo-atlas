# 1ceve/pawpress

⭐ 9 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/1ceve/pawpress) · 个人维护 · 中文 README

**让服务器上的 AI agent 远程按下 Mac Xcode 的构建键并装机**

一个 shell 工具，架起服务器与 Mac 之间的 SSH 反向隧道：agent（或脚本、本人）触发后，通过 AppleScript 请已打开的 Xcode 按下 ▶，把应用构建并安装到 iPhone 或模拟器，绕开 SSH 下 xcodebuild 无法访问 keychain 签名的限制。提供模拟器截图让 agent 自检、签名 7 天到期自动续期、Mac 端弹窗与 agent 交互，并附带可放入 Claude Code 的 skill。要求 Mac 登录且唤醒、与手机同一 Wi-Fi；在 macOS 26 / Xcode 26 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 AppleScript 驱动已打开的 Xcode 按 ▶，避开 SSH keychain 签名问题
- 模拟器截图命令（pawpress shot）供 agent 自检结果
- 免费 Apple ID 签名 7 天到期的 cron 自动续期
- 附带 Claude Code skill 与 Mac 端弹窗回传用户选择

## 适用场景

- 服务器上的 Claude Code / Codex 改完原生代码后自动装到手机
- agent 先在模拟器装机截图自检，再叫人来验收
- 写脚本批量触发 Xcode 构建安装而无需点 GUI

## 场景标签

 · 领域:开发者工具/iOS 构建自动化

## 证据(README 行号)

> L13: Press ▶ in Xcode on your Mac, from your server: build, install on an iPhone or simulator, open it,
> L14: and find out whether it worked. It can also screenshot the simulator, so an AI agent can check its
> L180: Put `skill/` in `~/.claude/skills/pawpress/` on the server. Claude will install,

## 星数曲线

```mermaid
xychart-beta
    title "1ceve/pawpress 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 4 --> 10
    line [5, 9, 9]
```

2026-12-18 5 → 2026-12-23 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `23b968ac6e1d` · [字段定义](../../DATASET.md)*
