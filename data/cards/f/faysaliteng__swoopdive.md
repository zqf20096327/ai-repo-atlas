# faysaliteng/swoopdive

⭐ 5 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/faysaliteng/swoopdive) · [官网](https://swoopdive.com) · 组织维护

**让 AI 用真实鼠标键盘操控你的电脑的开源桌面自动化工具**

SwoopDive 是一个 MCP 服务器形式的桌面自动化程序，让用户选择的 AI 模型通过真实鼠标与键盘操作本机应用：打开程序、点击、输入、核验结果并汇报，支持语音输入（49 种语言）与本地合成语音回复（41 种语言），在 Mac 上还能通过呼叫程序代打电话。可用已有的订阅计划（无需 API key）、26 种以上服务密钥或本地模型（Ollama/LM Studio 等）驱动；提供 macOS/Windows/Linux 安装包与 AppImage，主程序用 Rust 编写约 5 MB。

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

- 通过 MCP 让 Claude 等模型无需 API key 操控真实鼠标键盘
- 本地语音识别与 41 种语言的自然语音合成，可随时插话打断
- Mac 上可拨打任意号码并以自然语音通话（目前仅限 Mac）
- 可预测移动物体轨迹并跟踪点击，用户操作时自动暂停让位

## 适用场景

- 一句话完成回邮件、填表单、订餐位、整理文件夹等整套操作
- 用语音口述让电脑替你打电话预约或传话
- 让 AI 在你指定的时间自动处理消息或执行任务
- 无鼠标或视觉障碍用户通过语音和自然语言操控电脑

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: SwoopDive gives your AI a real mouse and a real keyboard. It opens your apps, clicks, types, checks the result and 
> L6: SwoopDive MCP server
> L115: - **Your AI, your plan.** Claude, ChatGPT, Grok, Kimi, Cursor or Copilot with the plan you already pay for; any AP

## 星数曲线

```mermaid
xychart-beta
    title "faysaliteng/swoopdive 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `62a6fe33f471` · [字段定义](../../DATASET.md)*
