# AVADSA25/codec

⭐ 107 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AVADSA25/codec) · [官网](https://opencodec.org/) · 个人维护

**macOS 本地语音控制 AI 工作站：语音操作电脑与多智能体**

CODEC 引擎把 Mac 变成完全本地运行的语音控制 AI 工作站，包含 7 个子产品：语音命令层与视觉鼠标控制（Whisper 转写、UI-TARS 定位屏幕元素并点击）、免手打字听写、右键 8 项 AI 服务、250K 上下文聊天与 12 个自主 agent crew、浏览器 IDE、实时语音通话、远程仪表盘与审计日志。支持接入本地或云端 LLM，并可同时作为 MCP 客户端与服务端连接 Claude、Cursor、VS Code。MIT 许可，无云端强制依赖；README 未展示安装步骤全文（相关命令位于可见范围之外）。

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

- 语音+视觉鼠标控制：截图后由 UI-TARS 模型返回像素坐标并点击
- 94 个技能，多数直接触发动作、绕过 LLM 调用
- 12 个自主 agent crew 与 Project 模式长时间无人值守运行
- 既是 MCP 客户端也是 MCP 服务端，可被 Claude/Cursor/VS Code 驱动

## 适用场景

- 通过语音让电脑点击屏幕按钮、操作各类应用
- 定时运行研究/简报/代码审查等多步骤 agent 任务
- 全程本地听写与消息润色，数据不出机器
- 通过浏览器从手机远程查看屏幕并向 Mac 下发指令

## 场景标签

`多智能体` `语音 Agent` `语音识别` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  CODEC turns a Mac into a voice-controlled AI workstation that runs 100% on your machine.
> L30: **Sovereign AI Workstation** turns a Mac into a voice-controlled AI workstation that you fully own. Give it a brain
> L43: - **Cursor and Claude Desktop talk to LLMs. CODEC turns your Mac into a tool the LLM can use** — over MCP. Claude (

## 星数曲线

```mermaid
xychart-beta
    title "AVADSA25/codec 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-11-22 107 → 2026-12-21 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `d90afe83e85f` · [字段定义](../../DATASET.md)*
