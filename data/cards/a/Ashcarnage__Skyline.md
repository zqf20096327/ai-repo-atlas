# Ashcarnage/Skyline

⭐ 4 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Ashcarnage/Skyline) · 个人维护

**macOS 开源语音桌面代理：说话即代你点击与输入**

面向 Mac 用户的语音驱动桌面自动化代理：设备端语音识别转为文本后，多角色 worker（监听、手、写者、检查者）并发拆解请求，通过自有指针在后台窗口点击与打字完成跨应用任务，步骤列表可勾选、可定位、可单独撤销。使用自有 Claude Code 或 OpenRouter 密钥接入模型；自带 18 个技能文件并可添加自定义 .md 技能；发送、删除等操作前先询问。需 Apple silicon、macOS 15+，从源码经 Xcode 构建，非 App Store 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端语音识别，音频不存储不上传（模型约 600 MB 一次性下载）
- 多 worker 并发：监听、手、写者、检查者各司其职
- 步骤列表可回溯定位并单独撤销，敏感操作先询问
- 自有指针在后台窗口与其他桌面操作，鼠标不被占用

## 适用场景

- 用语音让 Mac 跨应用完成邮件、日历、表格等操作
- 后台执行多步骤任务同时继续手头工作
- 自定义 .md 技能文件扩展特定工作流

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open-source voice agent for the Mac
> L5:  Say what you need. Skyline clicks and types it for you in the background, while you keep working.
> L17: - **Your choice of AI.** Use the Claude Code you already have, or a key from OpenRouter.

## 星数曲线

```mermaid
xychart-beta
    title "Ashcarnage/Skyline 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ba0cf26a2f64` · [字段定义](../../DATASET.md)*
