# ayeenp/class-attendance-agent

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ayeenp/class-attendance-agent) · 个人维护 · 中文 README

**替你留在网课教室并代答点名的 AI 代理**

一个让程序代用户出席在线课堂的代理：在 Skyroom、Adobe Connect、BigBlueButton 中以访客身份进入教室，用本机 TinyASR 免费转录语音，将语音、聊天、举手、状态、屏幕内容写入同一份课堂日志；每个句子后由一个廉价文本模型读取日志，决定不动作、按同学方式回答或通知用户。提供面向编码代理的 CLI（caa setup/join/status/events/report），输出 JSON，模型可经 OpenAI 兼容端点配置，通知经 Apprise/iMessage 发送，全程生成日志、时间线页面与课后报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 TinyASR 转录，声音不出本机
- 一个廉价文本模型读日志做决策，1.5 小时课约 3-5¢
- 内置 Skyroom、Adobe Connect、BigBlueButton 三平台适配，其他平台由编码代理写适配器
- 面向 Claude Code/Codex 等 coding agent 的 JSON CLI（caa setup/doctor/join/status/events/report）

## 适用场景

- 离开时让程序替自己留在网课教室
- 点名时自动应答，被提问时通知我
- 课后拿到课堂讲了什么、何时需要我的报告

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: Keeps you present in an online class while you're away. Everything goes into one class log: what is said (written do
> L12: room, **one cheap text model reads the log** and decides: do nothing, answer the way

## 星数曲线

```mermaid
xychart-beta
    title "ayeenp/class-attendance-agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4a7e2ecc5adc` · [字段定义](../../DATASET.md)*
