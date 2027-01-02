# PixelpathStudio/fasty

⭐ 10 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PixelpathStudio/fasty) · [官网](https://fasty.pixelpathstudio.in) · 组织维护

**语音驱动操作 Mac 的开源桌面 agent，自带密钥**

面向 macOS 终端用户的语音 agent：用户口述任务，应用读取屏幕、点击、输入、搜索并讲解，最多三个任务并行，用户接管时自动暂停。机制上采用快速执行与规划模型分工、步骤绑定屏幕状态校验、基于语音识别区分说话人；发送/删除/付款等操作默认需确认。限制：仅 Apple silicon 与 macOS 26+，需自备 OpenAI API key，语言跟随系统语言，自绘控件的应用较难操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音操控：读取屏幕、点击、输入、搜索并讲解，最多 3 个任务并行
- 说话人识别：区分用户语音与他人的声音及 Mac 自身声音
- 安全规则写入代码：发送/删除/付款前询问，拒绝 CAPTCHA、密码与银行相关操作
- 数据本地化：语音识别在本地，密钥存于 Keychain

## 适用场景

- 口述让应用代我处理发票、整理笔记等日常 Mac 操作
- 边工作边口头追加或纠正任务
- 让应用在真实网页上收集信息并讲解

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: Fasty works your Mac while you talk. Say what you want done and it reads the screen, clicks, types, searches and exp
> L7: It is a free, open-source app for macOS. You bring your own OpenAI API key; there is no Fasty account and no Fasty s
> L13: - **Works in your own apps.** It opens, reads, clicks and types in the apps and pages you already use.

## 星数曲线

```mermaid
xychart-beta
    title "PixelpathStudio/fasty 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-30 9 → 2027-01-02 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `35a51e8442ff` · [字段定义](../../DATASET.md)*
