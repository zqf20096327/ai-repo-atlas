# weijt606/deepdive

⭐ 4 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/weijt606/deepdive) · 个人维护 · 中文 README

**让 DeepSeek 模型按自然语言指令操作 Mac 的开源桌面应用**

面向 macOS 用户的计算机操作 Agent 应用：用户输入自然语言任务，应用通过 Accessibility API 读取前台窗口并编号元素，交由支持工具调用的模型返回点击/输入等动作并循环执行直到完成。语音经本机识别转文字后送模型，默认仅发送文本，可开视觉模式截屏。构建于 Swift，要求 macOS 14+，API key 存于 Keychain。声明为早期预览版，界面暂为中文；许可证为 MIT，定位非商业、与 DeepSeek 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 macOS Accessibility API 将窗口转为编号元素列表供模型决策
- 右 Option 按键语音输入，语音识别完全在本机进行
- 安全设计：应用级授权、默认黑名单、凭据脱敏、危险动作二次确认、随时中断
- 支持将完成的任务保存为 Skill 复用，匹配不当时回退到模型接管

## 适用场景

- 用一句自然语言让 Mac 自动完成应用内操作（如创建备忘录）
- 不碰键盘鼠标、按住按键口述任务并随时语音追加指令
- 把重复操作保存为 Skill 供日后一键重放

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L17: DeepDive is an open-source Mac app that operates your computer for you. Type a task in plain language, and it reads
> L100: 1. DeepDive reads the frontmost window through the macOS Accessibility API and turns it into a numbered list, such
> L101: 2. It sends that list and your task to the model, which replies with tool calls such as "click 12", "type text" or

## 星数曲线

```mermaid
xychart-beta
    title "weijt606/deepdive 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0de11524185b` · [字段定义](../../DATASET.md)*
