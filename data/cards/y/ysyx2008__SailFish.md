# ysyx2008/SailFish

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ysyx2008/SailFish) · [官网](http://www.sfterm.com) · 个人维护 · 中文 README

**个人桌面 AI 秘书：操作电脑、主动触达、记忆用户**

基于 Electron 的桌面智能体应用，定位为个人秘书而非纯聊天机器人。功能覆盖本地/SSH 终端操作、文件管理、浏览器桥接控制、Computer Use、三级记忆与本地知识库、待办/联系人/邮件/日历/办公文档技能，以及通过微信、钉钉、飞书、Slack、Telegram 等多渠道主动触达。不内置模型，需自备 API key，要求模型支持 Function Calling；支持本地 Ollama 离线运行。提供 macOS/Windows 安装包与无头 CLI，无官方 Linux 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地/SSH 终端、文件管理、浏览器桥接与 Computer Use 电脑操作能力
- 三级记忆 + 本地知识库，文档保留在本机
- Awaken/Watch 主动监控与多渠道触达（微信/钉钉/飞书/Slack/Telegram/Web）
- sailfish CLI 无头运行，支持 --sandbox 隔离

## 适用场景

- 让 AI 直接操作我的电脑：跑命令、读写文件、控制浏览器
- 通过微信/钉钉等 IM 随时联系我的秘书并接收主动提醒
- 内网或离线环境下用本地模型运行桌面智能体
- 用自然语言安排待办、邮件、日历与办公文档工作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L29: SailFish isn't a chatbot waiting for commands. It's a **personal secretary** living on your desktop — with its own 
> L131: SailFish does not ship a model — you bring an API key. Settings include one-click presets; configure several and s

## 星数曲线

```mermaid
xychart-beta
    title "ysyx2008/SailFish 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-23", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dd62f1ced880` · [字段定义](../../DATASET.md)*
