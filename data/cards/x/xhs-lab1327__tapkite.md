# xhs-lab1327/tapkite

⭐ 18 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/xhs-lab1327/tapkite) · [官网](https://xhs-lab1327.github.io/tapkite/) · 组织维护 · 中文 README

**macOS 按住说话的 AI 桌面助手，复用本机 Claude Code/Codex 账号**

TapKite 是一款开源 macOS 应用：通过按住手势（单指/黑白胶囊执行指令与听写，双指/右键交给 AI）操作屏幕上的元素，提供系统指令、窗口控制、输入框听写，以及改写文字、读文件、执行命令的 Agent 会话。AI 能力通过用户本机已登录的 Claude Code 或 Codex 提供，应用不另收 API key 或费用；也支持 Antigravity、Kimi Code 等后端。结果以决策卡/结果卡/确认卡/视图卡呈现，并提供日报、记忆与自动任务。README 声明使用未公开系统接口、不能上架 App Store，仅编译 arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住手势区分本地指令（黑白胶囊）与 AI 请求（彩色胶囊），前三种手势不经过 AI
- Agent 复用本机已登录的 Claude Code 或 Codex 会话，无需额外 API key
- 决策卡/结果卡/视图卡/确认卡四种结果卡片，视图卡在不联网沙盒运行
- 自带日报、记忆与自动任务，数据留在本机

## 适用场景

- 选中终端报错让 Agent 修改代码并跑通测试
- 按住输入框说话完成听写或改写文字
- 按住窗口或桌面说指令控制系统操作
- 对 Agent 设置每日定时或条件触发的自动任务

## 场景标签

`AI 助手` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: TapKite 是一个 macOS 应用：按住屏幕上的东西，说一句话或打几个字，它就去办。
> L14: 前三种不经过 AI。第四种用你本机已经登录的 Claude Code 或 Codex，TapKite 不另外要 API Key。
> L132: Agent 是一个完整的 Claude Code 或 Codex 会话。它知道你按在哪：按在选中的文字上，带的是选区；否则是手指下面那一段和前后文。回答出现在手边的对话卡片里：

## 星数曲线

```mermaid
xychart-beta
    title "xhs-lab1327/tapkite 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-12-30 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `474dc4043692` · [字段定义](../../DATASET.md)*
