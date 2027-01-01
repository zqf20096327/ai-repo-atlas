# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**把 Mac 变成全本地语音控制 AI 工作站的开源命令层**

CODEC 是运行在 macOS 上的语音命令层：语音唤醒与听写（Whisper 转写、Kokoro 语音）、视觉模型 UI-TARS 定位屏幕元素并用 pyautogui 点击、94 个技能（Google Workspace、Chrome、Spotify 等）多数绕过 LLM 直接执行。同时作为 MCP 客户端与服务端接入 Claude/Cursor/VS Code，内置自研约 795 行零依赖多 agent 运行时与 12 个 agent crews、7 个子产品。MIT 许可，声明无云依赖；运维依赖 PM2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音控制屏幕点击：截图 + UI-TARS 视觉模型返回像素坐标，无需辅助功能 API
- MCP 客户端与服务端双角色，可接入 Claude、Cursor、VS Code
- 约 795 行零依赖多 agent 运行时与 12 个可调度的 agent crews
- 审计日志按 16 类事件分类，JSON-line 存储、每行 HMAC 签名、保留 30 天

## 适用场景

- 完全在本地运行语音助手控制 Mac 上的应用与浏览器
- 通过 MCP 让 Claude/Cursor/VS Code 操控本机屏幕与应用
- 用语音听写在任意应用中实时输入并润色草稿
- 定时运行研究报告、邮件分拣、会议纪要等 agent 工作流

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain
> L43: - **Cursor and Claude Desktop talk to LLMs. CODEC turns your Mac into a tool the LLM can use** — over MCP. Claude (

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-12-02 107 → 2027-01-01 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9b6c9b492707` · [字段定义](../../DATASET.md)*
