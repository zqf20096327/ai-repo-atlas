# Manina-AI/manina

⭐ 286 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护

**用自有手机操作模型控制真实 iPhone/Android 的 CLI 工具**

Manina 提供 CLI 与 MCP 服务器，通过自有 phone-use 模型定位并操作真实手机屏幕：iPhone 经蓝牙配对后 AirPlay 镜像，Android 经 adb 视频流与 UHID 触控。用户可直接下达自然语言任务，也可通过 `manina skill install` 或 MCP 把手机控制能力交给 Claude Code、Codex 等编程/个人 agent。任务由 Manina 账号计费（Locate API 每次调用 $0.0003，新账号 $0.50 注册赠金）。Skydive 功能可用用户自己的 ChatGPT 账号以文字或语音控制手机（实验性，OpenAI 会接收屏幕与语音）。安装覆盖 macOS/Linux/Windows 及 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有 Manina-4B 模型定位并操作手机屏幕（ScreenSpot-v2 mobile 96.81% 开放权重版）
- iPhone 经 AirPlay 镜像、Android 经 scrcpy 视频流 + UHID 触控
- MCP 服务器与 skill 供 Claude Code/Codex/Cursor 等 agent 调用
- manina remote 经 Tailscale 供远程 agent 控制本机连接的手机

## 适用场景

- 让 AI agent 代为操作真实手机完成多步任务（如比价并加入购物车）
- 读取手机上的验证码并截图回传给远程 agent
- 用文字或语音驱动自己的 ChatGPT 账号控制手机
- 通过 Locate API 在截图中定位 UI 元素坐标

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L50: |**Model**|**Manina's own phone model**, trained to locate and act on phone screens|A general-purpose vision model|
> L194: manina skill install      # for Claude Code and Codex; `manina skill install claude` for one

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 308
    line [3, 37, 62, 66, 69, 79, 81, 269, 281]
```

2026-12-09 3 → 2026-12-19 281（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1299168d0033` · [字段定义](../../DATASET.md)*
