# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 组织维护

**macOS 本地语音控制 AI 工作站：说话看屏点按并运行 agent**

CODEC 是一个开源（MIT）的语音命令层，把 Mac 变成完全本地运行的 AI 工作站：Whisper 转写语音、UI-TARS 视觉模型定位屏幕元素并用 pyautogui 点击、Kokoro 合成语音回话；含 94 个技能（日历、邮件、Drive、浏览器自动化等，多数直接触发不经 LLM）、12 个多步 agent 工作流、实时语音通话、浏览器 IDE，并可同时作为 MCP 客户端与服务端接入 Claude/Cursor/VS Code。引擎零依赖自研运行时，不依赖 CrewAI/LangChain。产品品牌为 Sovereign AI Workstation，引擎代号 CODEC v3.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音看屏点按：截图→UI-TARS 视觉模型返回像素坐标→pyautogui 点击，无需辅助功能 API
- 94 个技能多数绕过 LLM 直接执行，按触发词特异性匹配
- 同时是 MCP 客户端与服务端，可被 Claude/Cursor/VS Code 驱动本机
- 约 800 行零依赖多 agent 运行时，含计划、权限门控与审计

## 适用场景

- 语音操作 Mac 应用与 Google Workspace，双手无需键盘鼠标
- 本地化运行语音助手与听写，数据不出机器
- 通过 agent 工作流自动生成研究报告、邮件分拣、会议纪要
- 手机浏览器远程查看屏幕并下发命令（经 Tunnel/VPN）

## 场景标签

`语音 Agent` `GUI 自动化` `Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain
> L64: 94 skills fire instantly: Google Calendar, Gmail, Drive, Docs, Sheets, Tasks, Keep, Chrome automation, web search, 

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-11-27 107 → 2026-12-26 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `35bd5efab081` · [字段定义](../../DATASET.md)*
